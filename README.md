# D01 Soldering Iron Viewer

**Native Windows live-view application for the D01 soldering iron with integrated Wi-Fi camera.**

The D01 is supplied with the XiView Pro mobile application for Android and iOS. This independent Windows viewer allows the camera footage to be displayed on a larger laptop or desktop monitor, making it more convenient to inspect small electronic components and solder joints.

The D01 Visual Soldering Iron was available through Kickstarter, see the project page: 

https://www.kickstarter.com/projects/832251555/d01-visual-soldering-iron-see-clearly-solder-precisely/description 

![D01 Soldering Iron Viewer screenshot](images/D01ScreenCapture.PNG)

## Download

Download the latest available version from the [Releases section](https://github.com/Viddeleer/Devices-D01-Soldering-Iron-Viewer/releases).

## Features

- Automatic discovery of Wi-Fi cameras broadcasting an SSID beginning with `YICOE-`, without requiring a hardcoded serial number.
- Automatic connection and reconnection, with best-effort restoration of the previous Wi-Fi connection on exit.
- Live MJPEG video reception directly from the camera, without a smartphone or internet connection.
- Resizable windowed mode, fullscreen fit mode and fullscreen fill mode.
- Cursor-centered digital zoom and image panning.
- Image rotation in 1° and 90° increments, with a default orientation of 180°.
- Real-time JPEG artifact reduction and high-quality image upscaling.
- Native Windows application written in C, using Windows system APIs without third-party runtime libraries.

## Getting started

1. Download the application from the Releases section and extract the archive if necessary.
2. Switch on the D01 camera.
3. Ensure that Wi-Fi is enabled on your Windows computer and disconnect the camera from XiView Pro if it is in use.
4. Start `D01Viewer.exe`. The application attempts to find and connect to the camera automatically.
5. Use the keyboard and mouse controls below to adjust the view.

The application may temporarily disconnect your computer from its usual Wi-Fi network. On exit, it attempts to restore the previous connection.

If automatic discovery fails, connect manually to the camera's `YICOE-xxxxx` Wi-Fi network through Windows settings and start the application. On some Windows 11 installations, Wi-Fi discovery may require location services and desktop application location permissions. Windows Firewall may also require permission for local network communication.

## Keyboard and mouse controls

| Key / mouse action | Function |
| --- | --- |
| `F` | Enter fullscreen fit mode from windowed mode; subsequent presses toggle between fit and fill modes. |
| `Esc` | Return to windowed mode. |
| `R` | Rotate the image 90° clockwise. |
| `←` | Rotate the image 1° counterclockwise. |
| `→` | Rotate the image 1° clockwise. |
| Mouse wheel up | Zoom in around the mouse cursor. |
| Mouse wheel down | Zoom out around the mouse cursor. |
| Left mouse button + drag | Pan the magnified image. |
| Mouse movement | Pan cropped footage in fullscreen fill mode at 1× zoom. |
| `Z` | Reset zoom and center the image. |
| `Alt` + `F4` | Exit the application and attempt to restore the previous Wi-Fi connection. |

Fullscreen fit preserves the entire image and may display black borders. Fullscreen fill preserves the aspect ratio but crops the image to fill the monitor. Digital zoom ranges from 1× to 12×.

## Image quality and processing

The tested D01 camera transmits a 480 × 480 pixel MJPEG stream with substantial, dynamically varying JPEG compression. No working camera-side setting for increasing resolution or JPEG quality has been identified.

To improve the displayed footage, the viewer applies the following processing stages automatically:

| Processing stage | Purpose |
| --- | --- |
| Quantization-aware deblocking | Reduces JPEG block-boundary discontinuities using the quantization information in the incoming frames. |
| Edge-preserving deringing | Reduces ringing artifacts while attempting to preserve fine edges. |
| Motion-adaptive temporal filtering | Reduces frame-to-frame fluctuations in stationary regions while limiting smoothing in moving regions. |
| Magic Kernel Sharp 2013 upscaling | Provides high-quality interpolation when enlarging the image. |

All four enhancements are enabled by default and have no user-facing disable controls. The processing is non-generative: it does not use AI to synthesize image details. Nevertheless, it cannot recover information lost through compression or limited sensor resolution, and filtering may alter the appearance of fine details.

## System requirements and compatibility

- Windows 10 or Windows 11 computer with a Wi-Fi adapter.
- D01 soldering iron with a compatible integrated Wi-Fi camera.
- No separate video codecs or third-party runtime libraries are required.

The viewer was developed using Microsoft Visual Studio 2017. Compatibility with every D01 hardware or firmware revision, and with other cameras using the same SSID prefix, has not been established. USB video capture is not supported; the tested device did not expose a USB data interface to Windows.

## Troubleshooting

If no video appears, ensure that the camera is powered on, the computer is connected to its Wi-Fi network and the mobile application is not actively using the camera. Check Windows Firewall settings and restart the camera if necessary.

For reproducible problems, use the [Issues section](https://github.com/Viddeleer/Devices-D01-Soldering-Iron-Viewer/issues) and include your Windows version, application version, a description of the problem and relevant excerpts from `D01Viewer.log`, if available. Remove device identifiers and other information you do not wish to disclose before posting logs publicly.

## Terms of use and disclaimer

### Non-commercial use

The software is provided free of charge for non-commercial use only. Commercial use requires prior permission from the author. All rights not expressly granted are reserved. Availability for download does not imply permission to redistribute, sublicense or commercially exploit the software.

### No warranty

THE SOFTWARE IS PROVIDED **“AS IS” AND “AS AVAILABLE”**, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, ACCURACY, RELIABILITY, AVAILABILITY AND NON-INFRINGEMENT.

The author makes no guarantee that the software will operate uninterrupted, error-free or securely, or that it will be compatible with any particular device, firmware version or Windows configuration. No obligation to provide maintenance, updates or technical support is assumed.

### Limitation of liability

To the maximum extent permitted by applicable law, the author shall not be liable for any claims, losses, injuries or damages arising out of or in connection with the software, its use or inability to use it, whether direct, indirect, incidental, special or consequential, including but not limited to damage to equipment, electronic components or property, loss of data, loss of use or personal injury, regardless of the legal basis of the claim.

Nothing in these terms excludes or limits liability or other rights where such exclusion or limitation is prohibited by applicable law.

### Safety notice

The software is intended solely as a supplementary visual aid. It is not a safety system, temperature controller or substitute for direct observation and safe soldering practices. Wireless video can be delayed, interrupted, frozen or visually altered by image processing. Do not rely exclusively on the displayed footage when handling a hot soldering iron. Stop soldering if the video becomes unreliable, and follow the device manufacturer's safety instructions.

Use of the software is at your own risk.

### Independence and trademarks

This is an independent, unofficial project. It is not affiliated with, endorsed by or supported by the D01 manufacturer or the developers of XiView Pro. Product names and trademarks belong to their respective owners and are used for identification purposes only.
