# Changelog

All notable changes to **Phoneport — free scrcpy GUI for Android screen mirroring** are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Planned
- Gamepad mapping editor
- Shared key-map profiles for popular games
- Record and replay input on several devices

## 1.3.8 — 31 December 2026

A maintenance release.

### Fixes

- Wireless pairing handles hidden SSIDs
- Recording keeps audio on sessions

## 1.3.7 — 30 December 2026

A maintenance release.

### Fixes

- Wireless pairing handles hidden SSIDs
- Recording keeps audio on sessions

## 1.3.6 — 28 December 2026

A maintenance release.

### Fixes

- Wireless pairing handles hidden SSIDs
- Recording keeps audio on sessions

## 1.3.5 — 26 December 2026

A maintenance release.

### Fixes

- Wireless pairing handles hidden SSIDs
- Recording keeps audio on sessions

## 1.3.4 — 25 December 2026

A maintenance release.

### Fixes

- Wireless pairing handles hidden SSIDs
- Recording keeps audio on sessions

## 1.3.3 — 24 December 2026

A maintenance release.

### Fixes

- Wireless pairing handles hidden SSIDs
- Recording keeps audio on long sessions

## 1.3.2 — 22 December 2026

A maintenance release.

### Fixes

- Wireless pairing handles hidden SSIDs
- Screen recording keeps audio on long sessions

## 1.3.1 — 18 December 2026

A maintenance release.

### Fixes

- Wireless pairing handles hidden SSIDs
- Screen recording keeps audio on long sessions

## 1.3.0 — 13 December 2026

A maintenance release.

### Fixes

- Wireless pairing handles hidden SSIDs
- Screen recording keeps audio on long sessions

## 1.2.9 — 10 December 2026

A maintenance release.

### Fixes

- Wireless pairing handles hidden SSIDs
- Screen recording keeps audio on long sessions

## 1.2.8 — 09 December 2026

A maintenance release.

### Fixes

- Wireless pairing survives a network switch
- Screen recording keeps audio on 3h sessions

## 1.2.7 — 07 December 2026

A maintenance release.

### Fixes

- Wireless pairing survives a USB disconnect mid-session
- Recording keeps audio on 2h sessions

## 1.2.0 — 06 December 2026

A maintenance release.

### Fixes

- Wireless pairing works with hidden SSIDs
- Screen recording keeps audio on long sessions

## 1.1.0 — 05 December 2026

A maintenance release.

### Fixes

- Wireless pairing survives a Wi-Fi reconnect
- APK drag-and-drop installs split APKs correctly

## [1.0.0] — 2026-11-26

First public release.

### Added
- **Mirroring and control** on the scrcpy 3.1 engine: ~35 ms over USB, up to 120 fps, H.264 / H.265 / AV1, hardware decoding.
- **Mouse and keyboard control** with a floating dock (Home, Back, Recents, volume, rotate, screenshot) and shortcuts; two-way clipboard sync.
- **Audio forwarding** (Android 11+) from playback or the phone microphone.
- **Wireless pairing** by QR code or six-digit code (Android 11+), network discovery, automatic reconnect.
- **Multi-device wall** with per-device presets and *Type on all*.
- **Game keymap** profiles: WASD joystick, keys to taps, mouse aim and fire, pointer lock.
- **Drag and drop**: APK install with progress, files to `Download`.
- **Recording** to MP4 / MKV with audio, full-resolution screenshots.
- **Camera as webcam** (Android 12+) via the *Phoneport Camera* virtual device; **virtual display** (Android 10+).
- Stream presets (Low latency / Balanced / Quality), screen off while mirroring, stay awake, always on top, signed auto-updates.
- Bundled `adb` (platform-tools 35) and the unmodified scrcpy server (Apache-2.0).

[Unreleased]: https://github.com/manemaidinferno/phoneport-scrcpy-gui/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/tag/v1.0.0
