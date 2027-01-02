<p align="center">
  <img src="overtilt_banner.png" alt="OverTilt" width="380" />
</p>

Offline-first off-road telemetry suite for Android phones, tablets, and head units featuring a real-time pitch & roll inclinometer, tilt alerts, GPS telemetry, offline/online vector trail maps, saved waypoints, and GPX track recording, preview & export.

> **Status:** Closed Beta — Currently in private testing with a small group of testers as development continues. Expect ongoing refinements, layout tweaks, and new features.

## Features
- **Dashboard:** All-in-one mounted HUD with live pitch & roll gauges, speed, altitude, trip distance, elevation gain/loss, heading, session timer, clock, and active waypoint guidance.
- **Inclinometer:** Full-screen pitch & roll gauges with live session peaks, customizable visual and audio tilt warnings, sensor damping (`FAST` / `TRAIL` / `HEAVY`), and axis inversion.
- **GPS Telemetry & Waypoints:** Works completely offline via your device's GPS receiver — live speed, compass heading, altitude, coordinates (hold to copy), categorized pins with import/export, and live bearing/distance guidance.
- **Trail Map & Offline Maps:** Vector maps with online and offline modes, downloadable country packs (internal storage or SD card), custom local `.pmtiles` support, optional hillshading, POI filters, and GPX route overlays.
- **GPX Track Recording:** Record, pause, and resume drives directly from GPS Telemetry or Trail Map with background logging and a live notification, plus elevation profile previews and `.gpx` export.
- **Customizable Cockpit UI:** Dark & Light themes, selectable accent colors (including custom), toggleable topographic contour backdrop, `NORMAL` / `LARGE` text scaling, optional top navigation bar, and adaptive scaling across phones, tablets, and head units.

## Planned Features
- **Portrait Mode:** Dedicated vertical layouts for upright mounts.
- **Vehicle Selection:** Selectable presets featuring known off-road rigs for the inclinometer gauges *(the 2-door XJ is just the placeholder)*.

## How It Works
- **Tilt & Inclinometer:** Uses your device's best available motion sensors (preferring gyro/accelerometer fusion so metal cabs don't throw it off, with automatic fallbacks) plus 3D mount zeroing so angled or overhead mounts read true.
- **Speed, Altitude & Heading:** Reads straight from your GPS chip off-grid — no cell signal or Google Play Services needed. Heading follows your actual travel direction while moving (so it won't spin wildly when parked), and speed stays locked at `0` at a standstill.
- **Maps, GPX & Waypoints:** Downloaded country packs, local `.pmtiles`, saved pins, and recorded `.gpx` tracks are all stored locally on your device, with background logging supported via a persistent notification. Internet is only used when you choose Online Map mode, enable online hillshading, or download offline map packs.

## Requirements
- **OS:** Android 7.0+ (API 24)
- **Sensors:** GPS & motion/tilt sensor (rotation vector, gravity, or accelerometer)

## Screenshots



## Safety & Reference Disclaimer
OverTilt is an informational reference tool designed for off-road enthusiasts. Pitch, roll, speed, heading, altitude, GPS, map, and GPX route data depend on device sensors, satellite reception, and third-party map sources, and may be inaccurate, outdated, delayed, or affected by mounting position, vibration, terrain, or weather.

This app is **not** a certified vehicle safety or navigation instrument and is not a substitute for sound driving judgment or real-world trail assessment. Always obey local laws, respect road and land closures, avoid interacting with your device while driving, and operate your vehicle safely. The developer (**@pistonslap.overland**) assumes no liability for any damage, injury, or loss resulting from the use of this app.

## Privacy Policy
OverTilt is built offline-first with zero accounts, zero ads, and zero data collection or tracking. Read the full [Privacy Policy](privacy-policy.md).

## Contact
- **Email:** [pistonslap.overland@gmail.com](mailto:pistonslap.overland@gmail.com)
- **Instagram:** [@pistonslap.overland](https://www.instagram.com/pistonslap.overland/)
