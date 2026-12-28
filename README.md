<p align="center">
  <img src="overtilt_banner.png" alt="OverTilt" width="380" />
</p>

Offline off-road telemetry HUD for Android featuring real-time pitch & roll inclinometer, tilt warnings, GPS speed, compass heading, altitude, saved waypoints, and offline GPX track recording, preview & export.

> **Status:** Public Beta (`v1.6-beta`) Expect layout tweaks, new features, and improvements as development continues.
> It should be stable, though it has only been tested on a limited number of devices. Don't hesitate to reach out if you run into any issues.

## Planned Features
- **GPS Maps:** offline and online maps features (under consideration)
- **Vehicle Selection:** Presets featuring known off-road rigs for the inclinometer gauges. (The 2Door XJ is a placeholder ^^)
- **Portrait Mode** *(considering)*: Optional vertical layout support for upright mounts.


## How It Works
- **Tilt & Inclinometer:** Uses your phone's best available motion sensors (preferring gyro/accel fusion so metal cabs don't throw it off, with automatic fallbacks) plus 3D calibration so angled or overhead mounts read true.
- **Speed, Altitude & Heading:** Reads straight from your GPS chip off-grid, no cell signal or Google Play Services needed. Heading follows your actual travel direction while moving (so it won't spin wildly when parked), and speed stays locked at `0` at a standstill.
- **GPX & Waypoints:** Saves tracks locally as `.gpx` files including background logging with a persistent notification and everything kept offline.


## Download

> **Requirements:** Android 7.0+ (API 24) · **Sensors:** GPS & tilt/motion sensor (rotation vector, gravity, or accelerometer;

- **[Download OverTilt_v1_6b.apk (v1.6b)](https://github.com/pistonslap-overland/overtilt-app/releases/download/v1.6b/OverTilt.v1.6b.apk)** 
- [v1.6b Release Page](https://github.com/pistonslap-overland/overtilt-app/releases/tag/v1.6b)

## Screenshots

| | |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/45a69578-4165-4a9b-bd95-78f801f773d0" alt="Screenshot_20261218_232918" width="420" /> | <img src="https://github.com/user-attachments/assets/7bfe631e-b82d-4e3f-bfc3-3fbfaab3a667" alt="Screenshot_20261218_233119" width="420" /> |
| <img src="https://github.com/user-attachments/assets/5a8efbe7-d308-41c5-b2f1-f8da233c36a4" alt="Screenshot_20261218_233108" width="420" /> | <img src="https://github.com/user-attachments/assets/a1c7d3f7-f4d2-4c9e-9e51-8609f265c1a2" alt="Screenshot_20261218_233034" width="420" /> |
| <img src="https://github.com/user-attachments/assets/26978169-ad49-4326-b271-45a780631a08" alt="Screenshot_20261218_232548" width="420" /> | <img src="https://github.com/user-attachments/assets/8c36efb9-9e72-4ab4-98f2-a8c21cb0afbb" alt="Screenshot_20261218_232430" width="420" /> |
| <img src="https://github.com/user-attachments/assets/9bf5303b-9a3d-4011-8a63-a980577cee85" alt="Screenshot_20261218_232611" width="420" /> | <img src="https://github.com/user-attachments/assets/5f866c51-a775-4285-bd00-485e5452406f" alt="Screenshot_20261218_232430" width="420" /> |


## Safety & Reference Disclaimer
OverTilt is an informational reference tool designed for off-road enthusiasts. Pitch, roll, speed, heading, altitude, and GPS readings depend on your device's internal sensors and satellite reception and may be inaccurate, delayed, or affected by mounting position, vibration, terrain, or weather.

This app is **not** a certified vehicle safety instrument or a substitute for sound driving judgment. Always obey local laws, avoid interacting with your device while driving, and operate your vehicle safely. The developer (**@pistonslap.overland**) assumes no liability for any damage, injury, or loss resulting from the use of this app.

## Privacy Policy
OverTilt works 100% offline with zero data collection or tracking. Read the full [Privacy Policy](privacy-policy.md).

## Contact
- **Email:** [pistonslap.overland@gmail.com](mailto:pistonslap.overland@gmail.com)
