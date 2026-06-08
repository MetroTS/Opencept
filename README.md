# Opencept
Developed for the HP Reverb G2 Omnicept
Gives full access to the Face Camera, Eye Cameras aswell as the PPG of the Omnicept sensor suite. These Sensors are fully exposed to do whatever you want with them. Stream over MJPEG to a different Software Solution, Record Data, Run local Models for Eye and Face Tracking, stream your Heartrate over OSC to VRChat.

Prerequisites:
- The Omnicept Runtime is still required at this time
- Mbuccia's Oasis Driver for WMR (The Suite can technically be used without a Headset Driver, but why would you bother if you can't see out of the thing)
- VRCFT (notable drivers include "Opencept Module" and if preferred "Babble")

Made as a unified Hub for all your extra sensor needs. No need to start up a convoluted stack of a program to expose the feed, one to capture it and one to send that over to VRC. Everything comes in one complete package. Made for Performance and Stability.

Roadmap:
- [x] Face Camera access
- [x] Stream Face Camera over MJPEG Server to an external Program
- [ ] Eye Tracking Camera Access
- [ ] Gaze Calibration (the native application for Omnicept is broken since WMR is no longer supported)
- [ ] PPG Sensor streamable over OSC
- [ ] Eliminate the use of the Omnicept Runtime
- [ ] if possible expose the Feeds as USB Devices (user preference)
- [ ] implement support for custom Face Tracking model
- [ ] implement support for custom Eye Tracking model

# Supported Devices
Initially developed just as a replacement for the Omnicept Runtime, or a more robust way to access sensor data without being a developer.
It is in consideration if other headsets can or will be supported. It is highly likely that Headsets with the same Eye Setup (VR4) can be supported. I will also have to wait for my Dream Air to arrive to test the XR5 chips.

Thats all for now folks.

> [!WARNING]
> This software is free and does not attempt to make a profit. \
> \
> **It is intended for NON-COMMERCIAL use only!** \
> User is responsible for ensuring that the software is only used in compliance with any Tobii license restrictions (for example, any commercial use requires separate permission from Tobii). \
> If you want to use the data for commercial purposes, you **MUST** use [Tobii Ocumen](https://www.tobii.com/products/software/data-analysis-tools/tobii-ocumen). \
> \
> The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages or other liability, whether in an action of contract, tort or otherwise, arising from, out of or in connection with the software or the use or other dealings in the software.
