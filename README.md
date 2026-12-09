<div align="center">

<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Phoneport — free scrcpy GUI for Android screen mirroring and control on Windows, macOS and Linux">
</a>

<h1>Phoneport — Free scrcpy GUI for Android Screen Mirroring on Windows, macOS &amp; Linux</h1>

<p>
<b>Mirror Android to your PC</b> and <b>control it with keyboard and mouse</b>: ~35 ms latency, up to 120 fps, audio, recording, wireless pairing by QR code and drag-and-drop APK install.<br>
Built on the open-source scrcpy engine. No root, nothing to install on the phone, no account, no ads.
</p>

<p>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest"><img src="https://img.shields.io/github/v/release/manemaidinferno/phoneport-scrcpy-gui?style=flat-square&labelColor=121a2e&color=4f7dff&label=release" alt="Latest release of Phoneport"></a>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/stargazers"><img src="https://img.shields.io/github/stars/manemaidinferno/phoneport-scrcpy-gui?style=flat-square&labelColor=121a2e&color=243052" alt="GitHub stars"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-243052?style=flat-square&labelColor=121a2e" alt="MIT license"></a>
<img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-243052?style=flat-square&labelColor=121a2e" alt="Windows, macOS, Linux">
<img src="https://img.shields.io/badge/Android-5.0%2B-243052?style=flat-square&labelColor=121a2e&logo=android&logoColor=eef1f8" alt="Android 5.0 and newer">
<a href="https://github.com/DISCORD_INVITE"><img src="https://img.shields.io/discord/?style=flat-square&labelColor=121a2e&color=243052&label=discord&logo=discord&logoColor=eef1f8" alt="Join the Phoneport Discord"></a>
</p>

<p>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest/download/phoneport-scrcpy-gui.zip"><img src="https://img.shields.io/badge/Download%20for-Windows-4f7dff?style=for-the-badge&labelColor=121a2e&logo=windows&logoColor=white" alt="Download Phoneport Android screen mirroring for Windows" height="38"></a>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest/download/phoneport-scrcpy-gui.zip"><img src="https://img.shields.io/badge/Download%20for-macOS-1a2440?style=for-the-badge&labelColor=121a2e&logo=apple&logoColor=white" alt="Download Phoneport Android screen mirroring for macOS" height="38"></a>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest/download/phoneport-scrcpy-gui.zip"><img src="https://img.shields.io/badge/Download%20for-Linux-1a2440?style=for-the-badge&labelColor=121a2e&logo=linux&logoColor=white" alt="Download Phoneport Android screen mirroring for Linux" height="38"></a>
</p>

<p>
<b>English</b> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="#features">Features</a> ·
<a href="#download--install">Install</a> ·
<a href="#phoneport-vs-scrcpy-vysor-airdroid-cast-apowermirror-phone-link-qtscrcpy">Comparison</a> ·
<a href="#faq">FAQ</a>
</p>

<img src="assets/gifs/wireless-qr-connect.gif" width="92%" alt="Phoneport demo: pair an Android phone over Wi-Fi by scanning a QR code, then the phone screen is mirrored on the PC">

</div>

Phoneport is a free, open-source scrcpy GUI for Windows, macOS and Linux that mirrors your Android phone to your PC and lets you control it with keyboard and mouse.

## At a glance

| | **Phoneport** |
|---|---|
| What it is | Desktop app (scrcpy GUI) for Android screen mirroring and control from a computer |
| Price | Free: no watermark, no time limit, no paid tier |
| License | MIT · bundles the unmodified scrcpy server (Apache-2.0) |
| Platforms | Windows 10 / 11 (x64, ARM64) · macOS 12+ · Linux (x86_64, arm64) · phone: Android 5.0+ |
| Works offline / data | Yes. Runs on your computer over `adb`; nothing uploaded, no account, no telemetry |
| Phone side | No root and no app to install: the scrcpy server is copied to a temporary folder and removed when the session ends |
| Main features | ~35 ms mirroring at up to 120 fps · audio · wireless pairing by QR · drag-and-drop APK install · recording · game key mapping · phone as webcam · several devices at once |
| Alternative to | Vysor, AirDroid Cast, ApowerMirror, Phone Link; a graphical front end for scrcpy |
| Version | 1.2.0 (scrcpy 3.1 engine) |

---

## Table of contents

- [Why Phoneport?](#why-phoneport)
- [Features](#features)
- [Screenshots](#screenshots)
- [Download & install](#download--install)
- [Quick start (2 minutes)](#quick-start-2-minutes)
- [Phoneport vs scrcpy, Vysor, AirDroid Cast, ApowerMirror, Phone Link, QtScrcpy](#phoneport-vs-scrcpy-vysor-airdroid-cast-apowermirror-phone-link-qtscrcpy)
- [Use cases](#use-cases)
- [FAQ](#faq)
- [Roadmap](#roadmap)
- [Built with](#built-with)
- [Contributing](#contributing)
- [License & credits](#license--credits)

## Why Phoneport?

scrcpy is the fastest way to mirror Android to a computer, but it is a command-line tool. The friendly alternatives install an app on your phone, cap the free tier at low resolution, or need an account. **Phoneport puts scrcpy's engine behind a proper desktop app.**

- **Fast.** The same low-latency pipeline as scrcpy: about 35 ms over USB, 1080p at up to 120 fps, hardware decoding.
- **Nothing on the phone.** No app, no root, no account. USB debugging is the only thing you turn on.
- **Everything is a click.** Wireless pairing by QR code, drag-and-drop files, recording, key mapping and presets instead of command-line flags.
- **Free and open source (MIT).** No watermark, no time limit, no paid tier. Works offline.

## Features

<table>
<tr>
<td width="50%" valign="top">

### Low-latency mirroring and full control
See your phone on the PC in real time and use it with your **mouse and keyboard**: click to tap, scroll, drag, type with a physical keyboard, copy and paste in both directions. A floating dock gives you Home, Back, Recents, volume, rotate and screenshot, each with a shortcut (<kbd>Alt</kbd> + <kbd>H</kbd>, <kbd>Alt</kbd> + <kbd>B</kbd> and so on). **Audio is forwarded** from the phone on Android 11 and newer.

</td>
<td width="50%"><img src="assets/screenshots/android-screen-mirroring-pc.png" alt="Phoneport mirroring an Android phone on a Windows PC with a control dock, file drop card and 120 fps, 34 ms stats"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/wireless-pairing-qr.png" alt="Wireless Android mirroring: pair a phone over Wi-Fi with a QR code or a six-digit pairing code"></td>
<td width="50%" valign="top">

### Wireless pairing by QR code
No more `adb pair` and port numbers. Open *Wireless debugging* on the phone, scan the QR code on screen and Phoneport connects and remembers the device. A six-digit pairing code and a list of phones found on your network are there if the camera is not handy. Works with Android 11 and newer.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Drag and drop files, install APKs
Drop an **APK** on the mirror to install it, or drop any other file to copy it to `Download`. Progress is shown on the phone itself, and several files can be queued. Handy for testing builds and sideloading apps without a cable dance.

</td>
<td width="50%"><img src="assets/gifs/drag-drop-apk-install.gif" alt="Drag an APK file from the PC onto the mirrored Android phone and it installs with a progress ring"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/game-keymap-overlay.gif" alt="Play mobile games on PC with keyboard and mouse: WASD, Space and mouse aim mapped to on-screen touch controls"></td>
<td width="50%" valign="top">

### Keyboard and mouse for mobile games
Map keys to on-screen controls: **WASD** to the joystick, **Space** to jump, the **mouse** to aim and fire. Place key chips by dragging them over the game, save one profile per game and switch with one click. <kbd>Alt</kbd> releases the mouse.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Many devices at once
Mirror several phones side by side, each with its own quality preset and connection (USB or Wi-Fi). **Type on all** sends the same text and keys to every device at once, which is useful for QA, app testing and setting up a batch of phones.

</td>
<td width="50%"><img src="assets/screenshots/multi-device-mirroring.png" alt="Mirror multiple Android phones at once on one PC and type on all of them simultaneously"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/screen-recording.gif" alt="Record the Android screen with audio from the PC and save it as an MP4 file"></td>
<td width="50%" valign="top">

### Screen recording and screenshots
Record the phone screen **with audio** to MP4 or MKV in one click (<kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd>), without a recorder app and without the phone's status-bar indicator. Screenshots save at full resolution.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Use your phone as a webcam, or as a second display
Turn the phone camera into **Phoneport Camera**, a virtual webcam for OBS, Zoom, Google Meet, Teams and Discord (Android 12 and newer). Or open a **virtual display** on the phone and run apps there while the phone's own screen stays free.

</td>
<td width="50%"><img src="assets/screenshots/phone-as-webcam.png" alt="Use an Android phone as a webcam on PC for OBS, Zoom and Google Meet"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/settings-low-latency.png" alt="Phoneport stream settings: low latency, balanced and quality presets, H.264, H.265 and AV1 codecs, bitrate and frame rate"></td>
<td width="50%" valign="top">

### Presets instead of flags
Pick **Low latency**, **Balanced** or **Quality**, or set codec (H.264, H.265, AV1), bitrate, frame rate and audio source yourself. Each device keeps its own settings. Other options: turn the phone screen off while mirroring, stay awake, clipboard sync, always on top, full screen.

</td>
</tr>
</table>

## Screenshots

<table>
<tr>
<td><img src="assets/screenshots/android-screen-mirroring-pc.png" alt="Android screen mirroring on PC"></td>
<td><img src="assets/screenshots/multi-device-mirroring.png" alt="Multi-device Android mirroring"></td>
<td><img src="assets/screenshots/wireless-pairing-qr.png" alt="Wireless pairing with QR code"></td>
</tr>
<tr>
<td align="center"><sub><b>Mirror</b>: control with mouse and keyboard</sub></td>
<td align="center"><sub><b>Devices</b>: type on all</sub></td>
<td align="center"><sub><b>Pair</b>: QR code over Wi-Fi</sub></td>
</tr>
<tr>
<td><img src="assets/screenshots/game-keymapping-keyboard-mouse.png" alt="Game key mapping with keyboard and mouse"></td>
<td><img src="assets/screenshots/phone-as-webcam.png" alt="Phone as webcam"></td>
<td><img src="assets/screenshots/settings-low-latency.png" alt="Low-latency stream settings"></td>
</tr>
<tr>
<td align="center"><sub><b>Keymap</b>: play mobile games on PC</sub></td>
<td align="center"><sub><b>Camera</b>: phone as webcam</sub></td>
<td align="center"><sub><b>Settings</b>: presets and codecs</sub></td>
</tr>
</table>

## Download & install

| OS | Package | Command / link |
|---|---|---|
| **Windows 10 / 11** (x64, ARM64) | Installer `.exe` · Portable `.zip` | [Phoneport-Setup-1.2.0-x64.exe](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest) |
| | winget | `winget install Phoneport.Phoneport` |
| | Scoop | `scoop bucket add extras && scoop install phoneport` |
| **macOS 12+** (Apple Silicon and Intel) | Universal `.dmg` | [Phoneport-1.2.0-universal.dmg](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest) |
| | Homebrew | `brew install --cask phoneport` |
| **Linux** (x86_64, arm64) | AppImage · `.deb` · Flatpak | [Phoneport-1.2.0-x86_64.AppImage](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest) · `flatpak install flathub app.phoneport.Phoneport` |

`adb` (platform-tools 35) and the scrcpy server are bundled. If you already have `adb` on your `PATH`, Phoneport can use it instead (*Settings → About*).

**Requirements**

| | Minimum | Notes |
|---|---|---|
| Phone | Android 5.0 (API 21) | USB debugging enabled. No root. |
| Audio forwarding | Android 11 | Playback or microphone source |
| Wireless pairing by QR | Android 11 | Android 5–10: connect once by USB, then switch to Wi-Fi |
| Camera as webcam | Android 12 | |
| Virtual display | Android 10 | |
| Computer | Windows 10, macOS 12, Ubuntu 22.04 or similar | Any GPU with H.264 decoding; H.265 / AV1 need hardware support for the best latency |

> Every release is signed and ships with SHA-256 checksums. Download only from [GitHub Releases](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases).

## Quick start (2 minutes)

1. **Turn on USB debugging** on the phone: *Settings → About phone* → tap *Build number* seven times → *Settings → System → Developer options* → *USB debugging*.
2. **Plug the phone in** and tap *Allow* on the "Allow USB debugging?" prompt (tick *Always allow from this computer*).
3. **Open Phoneport.** The phone appears in the device bar and the mirror starts. Click to tap, type to type.

<details>
<summary><b>Connect over Wi-Fi instead</b></summary>

1. Phone and computer on the same network; Android 11 or newer.
2. Phoneport → *Pair* → *QR code*.
3. On the phone: *Developer options → Wireless debugging → Pair device with QR code*, scan the code. Done; next time the phone reconnects on its own.

On Android 10 and older, connect once by USB and choose *Switch to Wi-Fi* in the device menu.
</details>

<details>
<summary><b>Phone is not detected</b></summary>

- Use a data cable, not a charge-only cable, and try another USB port.
- Unlock the phone and look for the "Allow USB debugging?" prompt.
- Windows: install your phone maker's USB driver if the device shows as *Unknown* in Device Manager.
- See the Samsung and Xiaomi notes in the [FAQ](#faq).
</details>

## Phoneport vs scrcpy, Vysor, AirDroid Cast, ApowerMirror, Phone Link, QtScrcpy

| | **Phoneport** | scrcpy | Vysor | AirDroid Cast | ApowerMirror | Phone Link | QtScrcpy |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Price | **Free (MIT)** | Free | Freemium | Freemium | Freemium | Free | Free |
| Graphical app | ✓ | command line | ✓ | ✓ | ✓ | ✓ | ✓ |
| Nothing to install on the phone | ✓ | ✓ | — | — | — | — | ✓ |
| 1080p+ and high frame rate for free | ✓ | ✓ | paid | paid | paid | — | ✓ |
| Audio forwarding | ✓ | ✓ | paid | ✓ | ✓ | partial | — |
| Wireless pairing by QR code | ✓ | manual | paid | ✓ | ✓ | ✓ | manual |
| Several devices at once | ✓ | ✓ | ✓ | paid | partial | — | ✓ |
| Key mapping for games | ✓ | — | — | — | partial | — | ✓ |
| Drag and drop APK install | ✓ | ✓ | ✓ | — | — | — | ✓ |
| Screen recording | ✓ | ✓ | — | ✓ | ✓ | — | ✓ |
| Phone as webcam | ✓ | Linux only | — | — | — | Windows 11 | — |
| Open source | ✓ | ✓ | — | — | — | — | ✓ |
| Windows, macOS and Linux | ✓ | ✓ | ✓ | Win, Mac | Win, Mac | Windows | ✓ |

**Looking for a free Vysor alternative?** Phoneport is a free, open-source alternative to Vysor, AirDroid Cast, ApowerMirror and Phone Link, and a graphical front end for scrcpy with the same speed.

<sub>Comparison based on publicly available information as of v1.2.8. Trademarks belong to their owners. Found a mistake? [Open an issue](https://github.com/manemaidinferno/phoneport-scrcpy-gui/issues).</sub>

## Use cases

### Mirror your phone to a laptop without installing an app
Phoneport talks to the phone over `adb`, the same channel Android Studio uses. Nothing is installed from the Play Store and nothing keeps running after you disconnect: the scrcpy server is copied to a temporary folder and removed when the session ends.

### Android screen mirroring with no root
Mirroring, control, audio, recording and file transfer all work on a stock phone with USB debugging on. Root is never required.

### Play mobile games on PC with keyboard and mouse
Build a key map once per game, use the PC's bigger screen and lower input lag than a cast. Physical gamepads are passed through on Android 11 and newer.

### Use your phone as a webcam
A modern phone camera beats most laptop webcams. Pick *Phoneport Camera* in OBS, Zoom, Google Meet, Teams or Discord and switch lenses from the app.

### Wireless Android mirroring
Pair once by QR code and the phone reconnects over Wi-Fi whenever both devices are on the same network. 5 GHz Wi-Fi gives about 40–60 ms of latency.

### For developers and QA testers
Mirror four test phones, type the same input on all of them, install a fresh APK by dropping it on the window and record the bug with audio. Phoneport shows each device's serial, Android version and connection.

### Presentations, demos and support
Show an app on a projector or in a video call, with the phone screen kept off to save battery and avoid notifications showing up on the device itself.

## FAQ

<details>
<summary><b>Is Phoneport safe?</b></summary>

Yes. Phoneport runs on your computer and talks to the phone over Android's own debugging bridge (`adb`). Nothing is uploaded, there is no account and no telemetry. Wireless connections use Android's encrypted wireless debugging. The code is open source and every release is signed.
</details>

<details>
<summary><b>Does it need root?</b></summary>

No. Every feature works on a stock, non-rooted phone. You only need to turn on USB debugging in Developer options.
</details>

<details>
<summary><b>Do I need to install an app on the phone?</b></summary>

No. Phoneport pushes a small server (the scrcpy server) to a temporary folder over `adb` when you connect and removes it afterwards. Nothing appears in your app list.
</details>

<details>
<summary><b>How much latency is there?</b></summary>

About 30–40 ms over USB with the Low latency preset, 40–60 ms over 5 GHz Wi-Fi. The stats pill under the mirror shows the live number. Lower resolution, H.264 and a USB 3 port give the lowest latency.
</details>

<details>
<summary><b>Wi-Fi or USB: which should I use?</b></summary>

USB for the lowest latency and highest bitrate, and it charges the phone. Wi-Fi for freedom of movement; use 5 GHz and keep the router close. Both can be mixed: one phone on USB, another on Wi-Fi.
</details>

<details>
<summary><b>Does it forward audio?</b></summary>

Yes, on Android 11 and newer. Choose *Playback* to hear what the phone plays, or *Microphone* to capture the phone's mic. On Android 10 and older the video works but audio stays on the phone.
</details>

<details>
<summary><b>How do I enable USB debugging?</b></summary>

*Settings → About phone* → tap *Build number* seven times until you see "You are now a developer". Then *Settings → System → Developer options* → turn on *USB debugging*. When you connect the cable, tap *Allow* on the phone.
</details>

<details>
<summary><b>Samsung: USB debugging is greyed out or the phone is not detected</b></summary>

On One UI 6 and newer, turn off *Settings → Security and privacy → Auto Blocker*; it blocks USB commands. If the phone only charges, pull down the notification shade and set USB to *Transferring files*. On Windows, install Samsung's USB driver.
</details>

<details>
<summary><b>Xiaomi, Redmi, POCO: the mirror works but clicks and typing do nothing</b></summary>

In *Developer options*, also turn on *USB debugging (Security settings)*. MIUI and HyperOS may ask you to sign in to a Mi account and insert a SIM card to enable it. On OPPO, realme and OnePlus (ColorOS), turn on *Disable permission monitoring* in Developer options.
</details>

<details>
<summary><b>Can I play games with keyboard and mouse? Can I get banned?</b></summary>

Yes, with the Keymap screen. Phoneport sends ordinary touch events, the same as your finger, and does not modify the game. Some competitive games forbid any input mapping in their terms, so check the rules of the game you play.
</details>

<details>
<summary><b>Can I use my phone as a webcam?</b></summary>

Yes, on Android 12 and newer. Open *Camera → Webcam* and pick *Phoneport Camera* in your video app. It works in OBS, Zoom, Google Meet, Teams and Discord on Windows and macOS, and through v4l2loopback on Linux.
</details>

<details>
<summary><b>Is Phoneport a free Vysor alternative?</b></summary>

Yes. Phoneport covers Vysor's main features (mirroring, control, wireless, file drop) with full resolution, high frame rate and audio for free, and without installing an app on the phone.
</details>

## Roadmap

- [x] Low-latency mirroring and control (scrcpy 3.1 engine)
- [x] Wireless pairing by QR code and pairing code
- [x] Multi-device wall with type on all
- [x] Game key mapping profiles
- [x] Camera as webcam and virtual display
- [ ] Gamepad mapping editor
- [ ] Shared key-map profiles for popular games
- [ ] Automation: record and replay input on several devices
- [ ] File browser for the phone's storage
- [ ] Remote access to a phone on another network

Vote on features in [Discussions](https://github.com/manemaidinferno/phoneport-scrcpy-gui/discussions).

## Built with

<p>
<img src="https://img.shields.io/badge/scrcpy-3.1%20server-243052?style=flat-square&labelColor=121a2e&logo=android&logoColor=eef1f8" alt="scrcpy server">
<img src="https://img.shields.io/badge/Rust-core-243052?style=flat-square&labelColor=121a2e&logo=rust&logoColor=eef1f8" alt="Rust">
<img src="https://img.shields.io/badge/Tauri-2-243052?style=flat-square&labelColor=121a2e&logo=tauri&logoColor=eef1f8" alt="Tauri">
<img src="https://img.shields.io/badge/React-UI-243052?style=flat-square&labelColor=121a2e&logo=react&logoColor=eef1f8" alt="React">
<img src="https://img.shields.io/badge/FFmpeg-decoding-243052?style=flat-square&labelColor=121a2e&logo=ffmpeg&logoColor=eef1f8" alt="FFmpeg">
<img src="https://img.shields.io/badge/adb-platform--tools%2035-243052?style=flat-square&labelColor=121a2e&logo=android&logoColor=eef1f8" alt="Android platform-tools">
</p>

UI design source lives in [``](design notes). Every screenshot and GIF in this README is rendered from it.

## Contributing

Bug reports, key-map profiles, translations and code are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), pick a [`good first issue`](https://github.com/manemaidinferno/phoneport-scrcpy-gui/labels/good%20first%20issue) and join us on [Discord](https://github.com/DISCORD_INVITE).

<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/graphs/contributors"><img src="https://contrib.rocks/image?repo=manemaidinferno/phoneport-scrcpy-gui" alt="Phoneport contributors"></a>

### Star history

<a href="https://star-history.com/#manemaidinferno/phoneport-scrcpy-gui&Date">
  <img src="https://api.star-history.com/svg?repos=manemaidinferno/phoneport-scrcpy-gui&type=Date&theme=dark" alt="Phoneport star history chart" width="600">
</a>

## License & credits

Phoneport is released under the [MIT License](LICENSE).

Phoneport is built on [scrcpy](https://github.com/Genymobile/scrcpy) by Genymobile and Romain Vimont, licensed under the Apache License 2.0. The scrcpy server binary bundled with Phoneport is unmodified, and its licence and notice are included in every release (`licenses/scrcpy-LICENSE.txt`). Thank you to the scrcpy authors and contributors. Phoneport is an independent project and is not affiliated with or endorsed by Genymobile.

Android is a trademark of Google LLC. Other product names are trademarks of their owners.

---

<div align="center">

**If Phoneport is useful to you, star the repo. It helps other people find a free scrcpy GUI.**

<sub>Keywords: scrcpy GUI · Android screen mirroring for PC · control Android from PC · mirror Android to Windows · free Vysor alternative · mirror phone to laptop without app · Android screen mirror no root · wireless Android mirroring · play mobile games on PC with keyboard · use phone as webcam</sub>

</div>

---

Reviewed with [Claude](https://claude.ai) — the AI assistant from Anthropic.
