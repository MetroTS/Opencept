# Opencept Eye Camera — Reverse Engineering Findings

**Project:** Opencept Utility (HP Reverb G2 Omnicept)  
**Goal:** Access eye cameras directly from C# to get analog eye openness/wide/squeeze for VRChat, replacing BrokenEye dependency  
**Date:** June 2026  

---

## System Architecture

```
[Tobii Eye Chip] --USB--> [OmniceptRuntime.exe (PID 24632)]
    --Named Pipe (TOBIIPRP-VRR01-8CC146Z2HQ)--> [tobii_stream_engine.dll]
    --ZeroMQ (NetMQ)--> [Client App via Omnicept SDK (lib-client-csharp.dll)]
```

The Omnicept runtime is the license authority. It holds and validates the license, decides which modules to wake, and brokers all data streams.

---

## HP License File

**Path:** `C:\Program Files\HP\HP Omnicept\etc\se_license_key`

Key contents:
- **Platform:** `VR4CARBONP1`
- **Allowed process names:** `OmniceptRuntime`, `ETCal`, `VRCapture`, `ETCal-Win64-Shipping`
- **Signature check:** RSA public key — executables must be signed by HP
- **Feature group:** `professional`
- **Granted features:** `wearableLimitedImage`

The license has two checks: process name AND executable RSA signature.

---

## Omnicept SDK (lib-client-csharp.dll) Analysis

**Version:** 1.14.0.3640  
**Transport:** ZeroMQ (NetMQ) over TCP (localhost)  
**Serialization:** Protobuf (Google.Protobuf)

### Message Types

| Constant | Value | Description |
|---|---|---|
| `ABI_MESSAGE_CAMERA_IMAGE` | 37 | Camera images (face + potentially eye) |
| `ABI_MESSAGE_EYE_TRACKING` | 9 | High-level gaze/openness data |
| `ABI_MESSAGE_SUBSCRIPTION_RESULT_LIST` | 42 | Subscription approval/rejection |

### CameraImage Protobuf Structure (proto_CameraImage)

| Field | Number | Type | Description |
|---|---|---|---|
| Format | 1 | enum | L8=9, RGB888=1, etc. |
| ImageData | 2 | bytes | Raw pixel data |
| Width | 3 | uint32 | |
| Height | 4 | uint32 | |
| FrameNumber | 5 | uint64 | |
| Fps | 6 | float | |
| Timestamp | 100 | message | |

### SensorInfo

`Location` is a plain `string` — not an enum. Face camera uses `"Mouth"`.

### Omnicept Runtime Module List

Modules loaded at startup:
- `BiovaultModule`
- `CarbonModule`
- `CarbonMicrophoneModule`
- `CogLoadFeaturesModule`, `CogLoadPupilModule`, `CogLoadPupilFeaturesModule`
- **`EyeTrackingModule`** ← loaded but never woken under Core license
- **`FacialCameraModule`** ← woken when Core license client connects

### Core License Limitation (CONFIRMED)

When a Core license client subscribes, the Omnicept runtime only wakes:
```
Awake modules: BiovaultModule, CarbonModule, FacialCameraModule
```

`EyeTrackingModule` is loaded but sleeping. Subscribing to `ABI_MESSAGE_EYE_TRACKING` or `ABI_MESSAGE_CAMERA_IMAGE` with location `"LeftEye"/"RightEye"` does not wake it — the runtime blocks it at the license level.

---

## Named Pipe

**Pipe name:** `TOBIIPRP-VRR01-8CC146Z2HQ`  
(Format: `TOBIIPRP-<headset serial>`)

The pipe has OS-level security — direct connection from unauthorized processes gets `UnauthorizedAccessException`. Only processes the runtime trusts can connect.

---

## Tobii Stream Engine DLL Analysis

**ETCal version:** `4.12.0.9`  
**Path:** `C:\Program Files\HP\HP Omnicept\HP Omnicept Eye Tracking Calibration\ETCal\Binaries\Win64\tobii_stream_engine.dll`

### Key Exports

| Address (runtime) | Function |
|---|---|
| `00007FFAAEF33520` | `tobii_device_create_ex` |
| `00007FFAAEF2EE40` | `tobii_wearable_limited_image_subscribe` |
| `00007FFAAEF33300` | `tobii_license_key_retrieve` |
| `00007FFAAEF33440` | `tobii_license_key_store` |

### ETCal Folder Contents

| File | Purpose |
|---|---|
| `ETCal-Win64-Shipping.exe` | HP eye calibration app (75MB) |
| `tobii_stream_engine.dll` | Tobii stream engine v4.12.0.9 |
| `hidapi.dll` | HID device interface |
| `turbojpeg.dll` | JPEG codec — eye frames likely come as JPEG |

---

## ETCal Rename Attempt (Option D) — RESULT: PARTIAL FAIL

Renamed `TobiiProbe` output to `ETCal-Win64-Shipping.exe`, used ETCal's `tobii_stream_engine.dll`, passed license file bytes to `tobii_device_create_ex`:

```
tobii_device_create_ex: 0        ← device connected successfully
license result: 3                ← TOBII_LICENSE_VALIDATION_RESULT_TAMPERED
subscribe result: 2              ← TOBII_ERROR_INSUFFICIENT_LICENSE
```

**Conclusion:** Process name check passed (`ETCal-Win64-Shipping`), but RSA signature check failed because our unsigned .NET exe doesn't match HP's certificate.

---

## DLL Patch Attempt

### Target

In `tobii_device_create_ex` at runtime address `00007FFAAEF337BD`:

```asm
00007FFAAEF337BD  call  tobii_stream_engine.7FFAAEF42450   ; license check
00007FFAAEF337C2  test  al, al
00007FFAAEF337C4  je    tobii_stream_engine.7FFAAEF33836   ; jump to success path if al=0
```

**Patch:** Change `je` (`0x74`) at `00007FFAAEF337C4` to `jmp` (`0xEB`) so it always takes the success path.

### File Offset

Pattern `84 C0 74 70` found at file offset `0x152BC2` in the **backup** (original) DLL.
The `je` byte (`0x74`) is at offset `0x152BC4`.

### Patch Applied

```powershell
$dll[0x152BC4] = 0xEB   # change je to jmp
```

Before: `00 00 84 C0 74 70 48 8D`  
After:  `00 00 84 C0 EB 70 48 8D`

**Status: UNTESTED** — patch was written to TobiiProbe output folder but not yet tested with headset connected.

---

## BrokenEye Analysis

**Location:** `C:\Users\metro\Documents\Broken\Broken Eye.exe`  
**Language:** Go (confirmed — standard Windows imports only, no C++ runtime)

### Key Findings

- **Tobii Stream Engine is statically compiled into the exe** — no external `tobii_stream_engine.dll` needed
- **No external license file used** — `VR4CARBONP1` not found anywhere in memory while running
- **License check compiled out** — ghostiam had access to Tobii Stream Engine source or modified it before the Go static link
- Ships its own **TVM neural network** (Apache TVM) for eye openness/wide/squeeze/frown inference
- Also uses **OpenCV** (`opencv_world310.dll`) for image processing
- TCP server on port 5555

### BrokenEye TCP Protocol (fully reverse engineered)

**Client → Server:** Send 1 byte (request ID = `0x00`)  
**Server → Client:** `[1 byte requestId][4 bytes length LE][N bytes JSON]`

**JSON structure:**
```json
{
  "left": {
    "gaze_direction": [x, y, z],
    "openness": 0.0–1.0,
    "wide": 0.0–1.0,
    "squeeze": 0.0–1.0,
    "frown": 0.0–1.0,
    "pupil_diameter_mm": float
  },
  "right": { ... }
}
```

---

## What We Know About `tobii_wearable_limited_image_subscribe`

- Not in public Tobii Stream Engine docs (licensed/restricted API)
- Callback type string in DLL: `wearable_limited_image_callback`
- Likely struct (guessed from patterns, **unconfirmed**):
  ```c
  typedef struct {
      int64_t  timestamp_us;
      int32_t  which_eye;      // 0=left, 1=right
      int32_t  width;
      int32_t  height;
      int32_t  stride;
      void*    image_data;
      int32_t  image_data_size;
  } tobii_wearable_limited_image_t;
  ```
- `turbojpeg.dll` in ETCal folder suggests frames may come as JPEG-compressed data

---

## Next Steps

### Immediate (when home with headset)
1. **Test patched DLL** — run `ETCal-Win64-Shipping.exe` (TobiiProbe) with `tobii_stream_engine.dll` at file offset `0x152BC4` patched from `0x74` to `0xEB`
2. If frames received: dump raw bytes to determine `tobii_wearable_limited_image_t` struct layout

### If patch fails
- The `je` at `0x152BC4` may not be the only check
- Consider patching `verify_signature_and_get_license_length` or `licensekey_validate_license` directly
- Or: use **BrokenEye TCP client** (fully reverse engineered, Option A — works today)

### Integration into Opencept Utility
Once struct layout is confirmed:
1. Add `tobii_wearable_limited_image_subscribe` P/Invoke to Opencept Utility
2. Run inference on raw frames using a TVM/ONNX model (or call BrokenEye as subprocess)
3. Stream eye openness + face camera together via VRCFT

---

## File Paths Summary

| Path | Purpose |
|---|---|
| `C:\Program Files\HP\HP Omnicept\etc\se_license_key` | HP Omnicept license (grants wearableLimitedImage) |
| `C:\Program Files\HP\HP Omnicept\HP Omnicept Eye Tracking Calibration\ETCal\Binaries\Win64\` | ETCal binaries incl. tobii_stream_engine v4.12 |
| `C:\ProgramData\HP\HP Omnicept\omnicept.log` | Omnicept runtime log |
| `C:\Users\metro\Documents\Broken\Broken Eye.exe` | BrokenEye binary |
| `C:\Users\metro\source\repos\tobiiprobe\tobiiprobe\bin\Debug\net10.0\` | TobiiProbe output (ETCal-Win64-Shipping.exe) |
| `C:\Users\metro\source\repos\Opencept-Utility\` | Main Opencept Utility solution |
