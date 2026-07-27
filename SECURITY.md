# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| 1.0.x | Yes |
| < 1.0 | No |

## Reporting a vulnerability

Please **do not** open a public issue for security problems.
Use [GitHub private vulnerability reporting](https://github.com/manemaidinferno/phoneport-scrcpy-gui/security/advisories/new).

We aim to acknowledge reports within **48 hours** and ship a fix for confirmed critical issues within **7 days**.

## What Phoneport can access

Phoneport uses `adb`, so while a phone is connected it can do what USB debugging allows: read the screen, send input and copy files.
It only connects to devices you have authorised on the phone ("Allow USB debugging?" or Wireless debugging pairing).
You can revoke access at any time in *Developer options → Revoke USB debugging authorisations*.

## Official downloads only

Phoneport is distributed **only** through [GitHub Releases](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases), winget, Scoop, Homebrew and Flathub.
Every installer is code-signed and published with a SHA-256 checksum. Copies on other sites may contain malware.

## Privacy

Phoneport runs entirely on your computer, with no account and no telemetry. Video, audio and files go directly between the phone and the computer and never leave your network.
