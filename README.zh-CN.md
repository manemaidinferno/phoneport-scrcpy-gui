<div align="center">

<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Phoneport：免费的 scrcpy 图形界面，在 Windows、macOS 和 Linux 上实现安卓投屏与控制">
</a>

<h1>Phoneport — 免费 scrcpy 图形界面，在 Windows、macOS 和 Linux 上实现安卓投屏</h1>

<p>
<b>把安卓手机投屏到电脑</b>，并<b>用键盘和鼠标控制手机</b>：约 35 ms 延迟、最高 120 fps、声音转发、录屏、扫码无线配对，拖放即可安装 APK。<br>
基于开源的 scrcpy 引擎。无需 root，手机上无需安装任何东西，无需账号，没有广告。
</p>

<p>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest"><img src="https://img.shields.io/github/v/release/manemaidinferno/phoneport-scrcpy-gui?style=flat-square&labelColor=121a2e&color=4f7dff&label=release" alt="Phoneport 最新版本"></a>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/stargazers"><img src="https://img.shields.io/github/stars/manemaidinferno/phoneport-scrcpy-gui?style=flat-square&labelColor=121a2e&color=243052" alt="GitHub 星标数"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-243052?style=flat-square&labelColor=121a2e" alt="MIT 许可证"></a>
<img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-243052?style=flat-square&labelColor=121a2e" alt="Windows、macOS、Linux">
<img src="https://img.shields.io/badge/Android-5.0%2B-243052?style=flat-square&labelColor=121a2e&logo=android&logoColor=eef1f8" alt="Android 5.0 及以上">
<a href="https://github.com/DISCORD_INVITE"><img src="https://img.shields.io/discord/?style=flat-square&labelColor=121a2e&color=243052&label=discord&logo=discord&logoColor=eef1f8" alt="加入 Phoneport 的 Discord"></a>
</p>

<p>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest/download/phoneport-scrcpy-gui.zip"><img src="https://img.shields.io/badge/Download%20for-Windows-4f7dff?style=for-the-badge&labelColor=121a2e&logo=windows&logoColor=white" alt="下载 Phoneport 安卓投屏 Windows 版" height="38"></a>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest/download/phoneport-scrcpy-gui.zip"><img src="https://img.shields.io/badge/Download%20for-macOS-1a2440?style=for-the-badge&labelColor=121a2e&logo=apple&logoColor=white" alt="下载 Phoneport 安卓投屏 macOS 版" height="38"></a>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest/download/phoneport-scrcpy-gui.zip"><img src="https://img.shields.io/badge/Download%20for-Linux-1a2440?style=for-the-badge&labelColor=121a2e&logo=linux&logoColor=white" alt="下载 Phoneport 安卓投屏 Linux 版" height="38"></a>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <b>简体中文</b> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="#features">功能</a> ·
<a href="#download--install">安装</a> ·
<a href="#phoneport-vs-scrcpy-vysor-airdroid-cast-apowermirror-phone-link-qtscrcpy">对比</a> ·
<a href="#faq">常见问题</a>
</p>

<img src="assets/gifs/wireless-qr-connect.gif" width="92%" alt="Phoneport 演示：扫描二维码通过 Wi-Fi 配对安卓手机，随后手机画面投屏到电脑上">

</div>

Phoneport 是一款免费开源的 scrcpy 图形界面，支持 Windows、macOS 和 Linux，可以把安卓手机投屏到电脑，并用键盘和鼠标控制手机。

<a id="at-a-glance"></a>
## 一览

| | **Phoneport** |
|---|---|
| 是什么 | 桌面应用（scrcpy 图形界面），在电脑上对安卓手机进行投屏和控制 |
| 价格 | 免费：无水印、无时间限制、没有付费版 |
| 许可证 | MIT · 内置未经修改的 scrcpy server（Apache-2.0） |
| 平台 | Windows 10 / 11（x64、ARM64）· macOS 12+ · Linux（x86_64、arm64）· 手机：Android 5.0+ |
| 离线使用 / 数据 | 支持。通过 `adb` 在你的电脑上运行；不上传任何内容，无需账号，没有遥测 |
| 手机端 | 无需 root，无需安装 App：scrcpy server 会被复制到临时文件夹，会话结束后即被删除 |
| 主要功能 | 约 35 ms 投屏延迟，最高 120 fps · 声音转发 · 扫码无线配对 · 拖放安装 APK · 录屏 · 游戏键位映射 · 手机当摄像头 · 多台设备同时投屏 |
| 可替代 | Vysor、AirDroid Cast、ApowerMirror、Phone Link；也是 scrcpy 的图形化前端 |
| 版本 | 1.0.0（scrcpy 3.1 引擎） |

---

<a id="table-of-contents"></a>
## 目录

- [为什么选择 Phoneport？](#why-phoneport)
- [功能](#features)
- [截图](#screenshots)
- [下载与安装](#download--install)
- [快速上手（2 分钟）](#quick-start-2-minutes)
- [Phoneport 与 scrcpy、Vysor、AirDroid Cast、ApowerMirror、Phone Link、QtScrcpy 对比](#phoneport-vs-scrcpy-vysor-airdroid-cast-apowermirror-phone-link-qtscrcpy)
- [使用场景](#use-cases)
- [常见问题](#faq)
- [路线图](#roadmap)
- [技术栈](#built-with)
- [参与贡献](#contributing)
- [许可证与致谢](#license--credits)

<a id="why-phoneport"></a>
## 为什么选择 Phoneport？

scrcpy 是把安卓投屏到电脑最快的方式，但它是一个命令行工具。而那些上手简单的替代品，要么需要在手机上装 App，要么免费版限制在低分辨率，要么必须注册账号。**Phoneport 把 scrcpy 的引擎装进了一个真正好用的桌面应用。**

- **快。** 与 scrcpy 相同的低延迟管线：USB 连接约 35 ms，1080p 最高 120 fps，硬件解码。
- **手机上什么都不用装。** 不装 App，不用 root，不要账号。唯一需要打开的是 USB 调试。
- **一切点一下就行。** 扫码无线配对、拖放文件、录屏、键位映射和预设，取代命令行参数。
- **免费开源（MIT）。** 无水印、无时间限制、没有付费版。可离线使用。

<a id="features"></a>
## 功能

<table>
<tr>
<td width="50%" valign="top">

### 低延迟投屏与完整控制
在电脑上实时看到手机画面，并用**鼠标和键盘**操作：点击即触摸，滚动、拖动，用实体键盘打字，双向复制粘贴。悬浮控制栏提供主页、返回、最近任务、音量、旋转和截图，每个都有快捷键（<kbd>Alt</kbd> + <kbd>H</kbd>、<kbd>Alt</kbd> + <kbd>B</kbd> 等）。Android 11 及以上版本可**转发手机声音**。

</td>
<td width="50%"><img src="assets/screenshots/android-screen-mirroring-pc.png" alt="Phoneport 在 Windows 电脑上投屏安卓手机，带控制栏、文件拖放卡片以及 120 fps、34 ms 的状态数据"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/wireless-pairing-qr.png" alt="安卓无线投屏：通过二维码或六位配对码经 Wi-Fi 配对手机"></td>
<td width="50%" valign="top">

### 扫码无线配对
再也不用敲 `adb pair` 和端口号。在手机上打开*无线调试*，扫描屏幕上的二维码，Phoneport 就会连接并记住这台设备。手边不方便用摄像头时，还可以用六位配对码，或从局域网内发现的手机列表中选择。支持 Android 11 及以上版本。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 拖放文件，安装 APK
把 **APK** 拖到投屏窗口上即可安装，拖入其他文件则会复制到 `Download`。进度直接显示在手机画面上，还可以一次排队多个文件。测试安装包、侧载应用都很方便，不用来回插拔数据线。

</td>
<td width="50%"><img src="assets/gifs/drag-drop-apk-install.gif" alt="把 APK 文件从电脑拖到投屏中的安卓手机上，带进度环完成安装"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/game-keymap-overlay.gif" alt="在电脑上用键盘鼠标玩手游：WASD、空格和鼠标瞄准映射到屏幕上的触控按键"></td>
<td width="50%" valign="top">

### 用键盘鼠标玩手游
把按键映射到屏幕上的控件：**WASD** 对应摇杆，**空格**跳跃，**鼠标**瞄准和开火。把按键标签拖到游戏画面上即可摆放，每个游戏保存一套方案，一键切换。按 <kbd>Alt</kbd> 释放鼠标。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 多台设备同时投屏
多部手机并排投屏，每台都有自己的画质预设和连接方式（USB 或 Wi-Fi）。**全部输入**（Type on all）会把相同的文字和按键同时发送到所有设备，适合 QA、App 测试和批量设置手机。

</td>
<td width="50%"><img src="assets/screenshots/multi-device-mirroring.png" alt="在一台电脑上同时投屏多部安卓手机，并同时在所有手机上输入"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/screen-recording.gif" alt="在电脑上录制带声音的安卓屏幕，并保存为 MP4 文件"></td>
<td width="50%" valign="top">

### 录屏与截图
一键把手机屏幕**连同声音**录制为 MP4 或 MKV（<kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd>），不需要录屏 App，手机状态栏也不会出现录制提示。截图以原始分辨率保存。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 把手机当摄像头，或当第二块屏幕
把手机摄像头变成 **Phoneport Camera**，一个可用于 OBS、Zoom、Google Meet、Teams 和 Discord 的虚拟摄像头（Android 12 及以上）。也可以在手机上开一个**虚拟显示器**，在里面运行应用，手机自身的屏幕不受影响。

</td>
<td width="50%"><img src="assets/screenshots/phone-as-webcam.png" alt="把安卓手机当作电脑摄像头，用于 OBS、Zoom 和 Google Meet"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/settings-low-latency.png" alt="Phoneport 串流设置：低延迟、均衡和画质预设，H.264、H.265 和 AV1 编码，码率与帧率"></td>
<td width="50%" valign="top">

### 用预设代替命令行参数
选择**低延迟**（Low latency）、**均衡**（Balanced）或**画质**（Quality），或者自己设置编码（H.264、H.265、AV1）、码率、帧率和音频来源。每台设备都保存自己的设置。其他选项：投屏时关闭手机屏幕、保持唤醒、剪贴板同步、窗口置顶、全屏。

</td>
</tr>
</table>

<a id="screenshots"></a>
## 截图

<table>
<tr>
<td><img src="assets/screenshots/android-screen-mirroring-pc.png" alt="安卓投屏到电脑"></td>
<td><img src="assets/screenshots/multi-device-mirroring.png" alt="多设备安卓投屏"></td>
<td><img src="assets/screenshots/wireless-pairing-qr.png" alt="扫码无线配对"></td>
</tr>
<tr>
<td align="center"><sub><b>投屏</b>：用鼠标和键盘控制</sub></td>
<td align="center"><sub><b>设备</b>：全部同时输入</sub></td>
<td align="center"><sub><b>配对</b>：通过 Wi-Fi 扫码</sub></td>
</tr>
<tr>
<td><img src="assets/screenshots/game-keymapping-keyboard-mouse.png" alt="游戏键位映射，键盘鼠标操作"></td>
<td><img src="assets/screenshots/phone-as-webcam.png" alt="手机当摄像头"></td>
<td><img src="assets/screenshots/settings-low-latency.png" alt="低延迟串流设置"></td>
</tr>
<tr>
<td align="center"><sub><b>键位</b>：在电脑上玩手游</sub></td>
<td align="center"><sub><b>摄像头</b>：手机当摄像头</sub></td>
<td align="center"><sub><b>设置</b>：预设与编码</sub></td>
</tr>
</table>

<a id="download--install"></a>
## 下载与安装

| 系统 | 安装包 | 命令 / 链接 |
|---|---|---|
| **Windows 10 / 11**（x64、ARM64） | 安装程序 `.exe` · 便携版 `.zip` | [Phoneport-Setup-1.0.0-x64.exe](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest) |
| | winget | `winget install Phoneport.Phoneport` |
| | Scoop | `scoop bucket add extras && scoop install phoneport` |
| **macOS 12+**（Apple Silicon 和 Intel） | 通用版 `.dmg` | [Phoneport-1.0.0-universal.dmg](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest) |
| | Homebrew | `brew install --cask phoneport` |
| **Linux**（x86_64、arm64） | AppImage · `.deb` · Flatpak | [Phoneport-1.0.0-x86_64.AppImage](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest) · `flatpak install flathub app.phoneport.Phoneport` |

已内置 `adb`（platform-tools 35）和 scrcpy server。如果你的 `PATH` 里已经有 `adb`，Phoneport 也可以改用它（*Settings → About*，即“设置 → 关于”）。

**系统要求**

| | 最低要求 | 说明 |
|---|---|---|
| 手机 | Android 5.0（API 21） | 已开启 USB 调试。无需 root。 |
| 声音转发 | Android 11 | 来源可选播放声音或麦克风 |
| 扫码无线配对 | Android 11 | Android 5–10：先用 USB 连接一次，再切换到 Wi-Fi |
| 手机当摄像头 | Android 12 | |
| 虚拟显示器 | Android 10 | |
| 电脑 | Windows 10、macOS 12、Ubuntu 22.04 或同类系统 | 任何支持 H.264 解码的显卡均可；H.265 / AV1 需要硬件支持才能获得最低延迟 |

> 每个版本都经过签名，并附带 SHA-256 校验值。请只从 [GitHub Releases](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases) 下载。

<a id="quick-start-2-minutes"></a>
## 快速上手（2 分钟）

1. 在手机上**开启 USB 调试**：*设置 → 关于手机* → 连续点击*版本号*七次 → *设置 → 系统 → 开发者选项* → *USB 调试*（不同品牌的菜单位置可能略有不同）。
2. **用数据线连接手机**，在“允许 USB 调试吗？”弹窗中点击*允许*（勾选*一律允许使用这台计算机进行调试*）。
3. **打开 Phoneport。** 手机会出现在设备栏中，投屏随即开始。点击即触摸，打字即输入。

<details>
<summary><b>改用 Wi-Fi 连接</b></summary>

1. 手机和电脑连接同一个网络；Android 11 或更高版本。
2. Phoneport → *Pair*（配对）→ *QR code*（二维码）。
3. 在手机上：*开发者选项 → 无线调试 → 使用二维码配对设备*，扫描二维码。完成；之后手机会自动重新连接。

Android 10 及更早版本：先用 USB 连接一次，然后在设备菜单中选择 *Switch to Wi-Fi*（切换到 Wi-Fi）。
</details>

<details>
<summary><b>检测不到手机</b></summary>

- 使用能传数据的数据线，而不是只能充电的线，并换一个 USB 接口试试。
- 解锁手机，留意是否弹出“允许 USB 调试吗？”提示。
- Windows：如果设备管理器中显示为*未知设备*，请安装手机厂商的 USB 驱动。
- 三星和小米的注意事项见[常见问题](#faq)。
</details>

<a id="phoneport-vs-scrcpy-vysor-airdroid-cast-apowermirror-phone-link-qtscrcpy"></a>
## Phoneport 与 scrcpy、Vysor、AirDroid Cast、ApowerMirror、Phone Link、QtScrcpy 对比

| | **Phoneport** | scrcpy | Vysor | AirDroid Cast | ApowerMirror | Phone Link | QtScrcpy |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 价格 | **免费（MIT）** | 免费 | 免费增值 | 免费增值 | 免费增值 | 免费 | 免费 |
| 图形界面 | ✓ | 命令行 | ✓ | ✓ | ✓ | ✓ | ✓ |
| 手机上无需安装任何东西 | ✓ | ✓ | — | — | — | — | ✓ |
| 免费支持 1080p+ 和高帧率 | ✓ | ✓ | 付费 | 付费 | 付费 | — | ✓ |
| 声音转发 | ✓ | ✓ | 付费 | ✓ | ✓ | 部分 | — |
| 扫码无线配对 | ✓ | 手动 | 付费 | ✓ | ✓ | ✓ | 手动 |
| 多台设备同时投屏 | ✓ | ✓ | ✓ | 付费 | 部分 | — | ✓ |
| 游戏键位映射 | ✓ | — | — | — | 部分 | — | ✓ |
| 拖放安装 APK | ✓ | ✓ | ✓ | — | — | — | ✓ |
| 录屏 | ✓ | ✓ | — | ✓ | ✓ | — | ✓ |
| 手机当摄像头 | ✓ | 仅 Linux | — | — | — | Windows 11 | — |
| 开源 | ✓ | ✓ | — | — | — | — | ✓ |
| Windows、macOS 和 Linux | ✓ | ✓ | ✓ | Win、Mac | Win、Mac | Windows | ✓ |

**在找免费的 Vysor 替代品？** Phoneport 是 Vysor、AirDroid Cast、ApowerMirror 和 Phone Link 的免费开源替代品，也是 scrcpy 的图形化前端，速度与 scrcpy 相同。

<sub>对比基于 v1.0.0 发布时的公开信息。各商标归其各自所有者所有。发现错误？请[提交 issue](https://github.com/manemaidinferno/phoneport-scrcpy-gui/issues)。</sub>

<a id="use-cases"></a>
## 使用场景

### 不装 App，把手机投屏到笔记本电脑
Phoneport 通过 `adb` 与手机通信，这与 Android Studio 使用的是同一个通道。不会从应用商店安装任何东西，断开连接后也不会有任何程序继续运行：scrcpy server 会被复制到临时文件夹，会话结束后即被删除。

### 免 root 安卓投屏
投屏、控制、声音、录屏和文件传输，在开启 USB 调试的原厂系统手机上全部可用。任何时候都不需要 root。

### 在电脑上用键盘鼠标玩手游
每个游戏只需设置一次键位，就能享受电脑的大屏幕，输入延迟也比无线投射更低。Android 11 及以上版本可直通实体手柄。

### 把手机当摄像头
现代手机的摄像头比大多数笔记本自带摄像头都要好。在 OBS、Zoom、Google Meet、Teams 或 Discord 中选择 *Phoneport Camera*，并在应用内切换镜头。

### 安卓无线投屏
扫码配对一次，之后只要两台设备在同一个网络中，手机就会通过 Wi-Fi 自动重新连接。使用 5 GHz Wi-Fi 时延迟约为 40–60 ms。

### 面向开发者和 QA 测试人员
同时投屏四部测试机，在所有手机上输入相同内容，把新的 APK 拖到窗口上即可安装，并连同声音录下 bug。Phoneport 会显示每台设备的序列号、Android 版本和连接方式。

### 演示、展示与技术支持
在投影仪或视频会议中展示 App，同时保持手机屏幕关闭，既省电，也避免通知在手机上弹出。

<a id="faq"></a>
## 常见问题

<details>
<summary><b>Phoneport 安全吗？</b></summary>

安全。Phoneport 在你的电脑上运行，通过 Android 自带的调试桥（`adb`）与手机通信。不上传任何内容，没有账号，也没有遥测。无线连接使用 Android 的加密无线调试。代码开源，每个版本都经过签名。
</details>

<details>
<summary><b>需要 root 吗？</b></summary>

不需要。所有功能都能在未 root 的原厂系统手机上使用。你只需要在开发者选项中开启 USB 调试。
</details>

<details>
<summary><b>需要在手机上安装 App 吗？</b></summary>

不需要。连接时，Phoneport 通过 `adb` 把一个小型服务端（scrcpy server）推送到临时文件夹，用完后会将其删除。你的应用列表里不会出现任何东西。
</details>

<details>
<summary><b>延迟有多少？</b></summary>

使用低延迟（Low latency）预设时，USB 连接约 30–40 ms，5 GHz Wi-Fi 约 40–60 ms。投屏画面下方的状态条会实时显示数值。降低分辨率、使用 H.264 和 USB 3 接口可以获得最低延迟。
</details>

<details>
<summary><b>Wi-Fi 还是 USB：该用哪个？</b></summary>

USB 延迟最低、码率最高，还能给手机充电。Wi-Fi 则更自由；请使用 5 GHz 并让路由器靠近一些。两者可以混用：一部手机走 USB，另一部走 Wi-Fi。
</details>

<details>
<summary><b>能转发声音吗？</b></summary>

可以，需要 Android 11 及以上版本。选择 *Playback*（播放声音）可以听到手机播放的内容，选择 *Microphone*（麦克风）则采集手机的麦克风。在 Android 10 及更早版本上，画面可以正常投屏，但声音仍从手机播放。
</details>

<details>
<summary><b>如何开启 USB 调试？</b></summary>

*设置 → 关于手机* → 连续点击*版本号*七次，直到看到“您现在处于开发者模式”之类的提示。然后进入 *设置 → 系统 → 开发者选项* → 开启 *USB 调试*。连接数据线后，在手机上点击*允许*。
</details>

<details>
<summary><b>三星：USB 调试是灰色的，或者检测不到手机</b></summary>

在 One UI 6 及以上版本中，请关闭 *设置 → 安全和隐私 → 自动拦截器*（Auto Blocker），它会阻止 USB 命令。如果手机只充电，请下拉通知栏，把 USB 设置为*传输文件*。在 Windows 上，请安装三星的 USB 驱动。
</details>

<details>
<summary><b>小米、Redmi、POCO：能投屏，但点击和输入没有反应</b></summary>

在*开发者选项*中，还要开启 *USB 调试（安全设置）*。MIUI 和 HyperOS 可能要求你登录小米账号并插入 SIM 卡才能开启。在 OPPO、realme 和一加（ColorOS）上，请在开发者选项中开启*禁止权限监控*。
</details>

<details>
<summary><b>能用键盘鼠标玩游戏吗？会被封号吗？</b></summary>

可以，使用 Keymap（键位映射）界面即可。Phoneport 发送的是普通的触摸事件，和你的手指一样，不会修改游戏。但有些竞技类游戏在用户协议中禁止任何形式的按键映射，所以请查看你所玩游戏的规则。
</details>

<details>
<summary><b>可以把手机当摄像头吗？</b></summary>

可以，需要 Android 12 及以上版本。打开 *Camera → Webcam*（摄像头 → 网络摄像头），然后在视频应用中选择 *Phoneport Camera*。在 Windows 和 macOS 上可用于 OBS、Zoom、Google Meet、Teams 和 Discord，在 Linux 上通过 v4l2loopback 使用。
</details>

<details>
<summary><b>Phoneport 是免费的 Vysor 替代品吗？</b></summary>

是的。Phoneport 覆盖了 Vysor 的主要功能（投屏、控制、无线连接、文件拖放），并且免费提供全分辨率、高帧率和声音转发，手机上也无需安装 App。
</details>

<a id="roadmap"></a>
## 路线图

- [x] 低延迟投屏与控制（scrcpy 3.1 引擎）
- [x] 通过二维码和配对码无线配对
- [x] 多设备墙，支持全部同时输入
- [x] 游戏键位映射方案
- [x] 手机摄像头当网络摄像头，以及虚拟显示器
- [ ] 手柄映射编辑器
- [ ] 热门游戏的共享键位方案
- [ ] 自动化：在多台设备上录制并回放输入
- [ ] 手机存储文件浏览器
- [ ] 远程访问其他网络中的手机

欢迎在 [Discussions](https://github.com/manemaidinferno/phoneport-scrcpy-gui/discussions) 中为功能投票。

<a id="built-with"></a>
## 技术栈

<p>
<img src="https://img.shields.io/badge/scrcpy-3.1%20server-243052?style=flat-square&labelColor=121a2e&logo=android&logoColor=eef1f8" alt="scrcpy server">
<img src="https://img.shields.io/badge/Rust-core-243052?style=flat-square&labelColor=121a2e&logo=rust&logoColor=eef1f8" alt="Rust">
<img src="https://img.shields.io/badge/Tauri-2-243052?style=flat-square&labelColor=121a2e&logo=tauri&logoColor=eef1f8" alt="Tauri">
<img src="https://img.shields.io/badge/React-UI-243052?style=flat-square&labelColor=121a2e&logo=react&logoColor=eef1f8" alt="React">
<img src="https://img.shields.io/badge/FFmpeg-decoding-243052?style=flat-square&labelColor=121a2e&logo=ffmpeg&logoColor=eef1f8" alt="FFmpeg">
<img src="https://img.shields.io/badge/adb-platform--tools%2035-243052?style=flat-square&labelColor=121a2e&logo=android&logoColor=eef1f8" alt="Android platform-tools">
</p>

UI 设计源文件位于 [``](design notes)。本 README 中的所有截图和 GIF 都由它渲染生成。

<a id="contributing"></a>
## 参与贡献

欢迎提交 bug 报告、键位方案、翻译和代码。请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，挑一个 [`good first issue`](https://github.com/manemaidinferno/phoneport-scrcpy-gui/labels/good%20first%20issue)，并到 [Discord](https://github.com/DISCORD_INVITE) 加入我们。

<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/graphs/contributors"><img src="https://contrib.rocks/image?repo=manemaidinferno/phoneport-scrcpy-gui" alt="Phoneport 贡献者"></a>

### Star 历史

<a href="https://star-history.com/#manemaidinferno/phoneport-scrcpy-gui&Date">
  <img src="https://api.star-history.com/svg?repos=manemaidinferno/phoneport-scrcpy-gui&type=Date&theme=dark" alt="Phoneport Star 历史图表" width="600">
</a>

<a id="license--credits"></a>
## 许可证与致谢

Phoneport 基于 [MIT 许可证](LICENSE) 发布。

Phoneport 构建于 Genymobile 和 Romain Vimont 开发的 [scrcpy](https://github.com/Genymobile/scrcpy) 之上，scrcpy 采用 Apache License 2.0 许可。Phoneport 内置的 scrcpy server 二进制文件未经任何修改，其许可证和声明文件随每个版本一同提供（`licenses/scrcpy-LICENSE.txt`）。感谢 scrcpy 的作者和贡献者。Phoneport 是一个独立项目，与 Genymobile 无关联，也未获得 Genymobile 的认可或背书。

Android 是 Google LLC 的商标。其他产品名称均为其各自所有者的商标。

---

<div align="center">

**如果 Phoneport 对你有用，请给仓库点个 Star。这能帮助更多人找到一款免费的 scrcpy 图形界面。**

<sub>关键词：scrcpy 图形界面 · 安卓投屏 · 手机投屏到电脑 · 电脑控制手机 · 安卓投屏到 Windows · 免费 Vysor 替代 · 免安装 App 投屏到笔记本 · 免 root 安卓投屏 · 安卓无线投屏 · 电脑键鼠玩手游 · 手机当电脑摄像头 · 免费开源</sub>

</div>
