<div align="center">

<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Phoneport — Windows, macOS और Linux पर Android screen mirroring और कंट्रोल के लिए फ्री scrcpy GUI">
</a>

<h1>Phoneport — Windows, macOS और Linux पर Android Screen Mirroring के लिए फ्री scrcpy GUI</h1>

<p>
<b>Android फोन को PC पर mirror करें</b> और <b>कीबोर्ड-माउस से कंट्रोल करें</b>: ~35 ms latency, 120 fps तक, ऑडियो, रिकॉर्डिंग, QR कोड से wireless pairing और drag-and-drop से APK install।<br>
ओपन-सोर्स scrcpy इंजन पर बना। न root, न फोन पर कुछ install करना, न अकाउंट, न ऐड।
</p>

<p>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest"><img src="https://img.shields.io/github/v/release/manemaidinferno/phoneport-scrcpy-gui?style=flat-square&labelColor=121a2e&color=4f7dff&label=release" alt="Phoneport का लेटेस्ट रिलीज़"></a>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/stargazers"><img src="https://img.shields.io/github/stars/manemaidinferno/phoneport-scrcpy-gui?style=flat-square&labelColor=121a2e&color=243052" alt="GitHub stars"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-243052?style=flat-square&labelColor=121a2e" alt="MIT लाइसेंस"></a>
<img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-243052?style=flat-square&labelColor=121a2e" alt="Windows, macOS, Linux">
<img src="https://img.shields.io/badge/Android-5.0%2B-243052?style=flat-square&labelColor=121a2e&logo=android&logoColor=eef1f8" alt="Android 5.0 और उससे नया">
<a href="https://github.com/DISCORD_INVITE"><img src="https://img.shields.io/discord/?style=flat-square&labelColor=121a2e&color=243052&label=discord&logo=discord&logoColor=eef1f8" alt="Phoneport के Discord से जुड़ें"></a>
</p>

<p>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest/download/phoneport-scrcpy-gui.zip"><img src="https://img.shields.io/badge/Download%20for-Windows-4f7dff?style=for-the-badge&labelColor=121a2e&logo=windows&logoColor=white" alt="Windows के लिए Phoneport Android screen mirroring डाउनलोड करें" height="38"></a>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest/download/phoneport-scrcpy-gui.zip"><img src="https://img.shields.io/badge/Download%20for-macOS-1a2440?style=for-the-badge&labelColor=121a2e&logo=apple&logoColor=white" alt="macOS के लिए Phoneport Android screen mirroring डाउनलोड करें" height="38"></a>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest/download/phoneport-scrcpy-gui.zip"><img src="https://img.shields.io/badge/Download%20for-Linux-1a2440?style=for-the-badge&labelColor=121a2e&logo=linux&logoColor=white" alt="Linux के लिए Phoneport Android screen mirroring डाउनलोड करें" height="38"></a>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <b>हिन्दी</b> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="#features">फीचर्स</a> ·
<a href="#download--install">इंस्टॉल</a> ·
<a href="#phoneport-vs-scrcpy-vysor-airdroid-cast-apowermirror-phone-link-qtscrcpy">तुलना</a> ·
<a href="#faq">FAQ</a>
</p>

<img src="assets/gifs/wireless-qr-connect.gif" width="92%" alt="Phoneport डेमो: QR कोड स्कैन करके Wi-Fi पर Android फोन pair करें, फिर फोन की स्क्रीन PC पर mirror होती है">

</div>

Phoneport Windows, macOS और Linux के लिए एक फ्री, ओपन-सोर्स scrcpy GUI है, जो आपके Android फोन की स्क्रीन को PC पर mirror करता है और आपको कीबोर्ड और माउस से फोन कंट्रोल करने देता है।

<a id="at-a-glance"></a>
## एक नज़र में

| | **Phoneport** |
|---|---|
| यह क्या है | कंप्यूटर से Android screen mirroring और कंट्रोल के लिए desktop app (scrcpy GUI) |
| कीमत | फ्री: न watermark, न time limit, न कोई paid प्लान |
| लाइसेंस | MIT · इसमें बिना बदलाव वाला scrcpy server (Apache-2.0) शामिल है |
| प्लेटफ़ॉर्म | Windows 10 / 11 (x64, ARM64) · macOS 12+ · Linux (x86_64, arm64) · फोन: Android 5.0+ |
| ऑफ़लाइन / डेटा | हाँ, ऑफ़लाइन चलता है। `adb` के ज़रिए आपके कंप्यूटर पर ही चलता है; कुछ भी upload नहीं होता, न अकाउंट, न telemetry |
| फोन की तरफ़ | न root, न कोई app install: scrcpy server एक temporary फ़ोल्डर में कॉपी होता है और session खत्म होने पर हटा दिया जाता है |
| मुख्य फीचर्स | 120 fps तक ~35 ms mirroring · ऑडियो · QR से wireless pairing · drag-and-drop APK install · रिकॉर्डिंग · गेम key mapping · फोन को webcam बनाएं · एक साथ कई डिवाइस |
| इनका विकल्प | Vysor, AirDroid Cast, ApowerMirror, Phone Link; scrcpy का ग्राफ़िकल front end |
| वर्ज़न | 1.0.0 (scrcpy 3.1 इंजन) |

---

<a id="table-of-contents"></a>
## विषय-सूची

- [Phoneport क्यों?](#why-phoneport)
- [फीचर्स](#features)
- [स्क्रीनशॉट](#screenshots)
- [डाउनलोड और इंस्टॉल](#download--install)
- [क्विक स्टार्ट (2 मिनट)](#quick-start-2-minutes)
- [Phoneport बनाम scrcpy, Vysor, AirDroid Cast, ApowerMirror, Phone Link, QtScrcpy](#phoneport-vs-scrcpy-vysor-airdroid-cast-apowermirror-phone-link-qtscrcpy)
- [इस्तेमाल के तरीके](#use-cases)
- [FAQ](#faq)
- [रोडमैप](#roadmap)
- [किससे बना है](#built-with)
- [योगदान करें](#contributing)
- [लाइसेंस और क्रेडिट](#license--credits)

<a id="why-phoneport"></a>
## Phoneport क्यों?

Android को कंप्यूटर पर mirror करने का सबसे तेज़ तरीका scrcpy है, लेकिन यह command-line टूल है। जो आसान विकल्प हैं, वे या तो फोन पर app install करवाते हैं, या फ्री वर्ज़न में low resolution तक सीमित रखते हैं, या अकाउंट माँगते हैं। **Phoneport scrcpy के इंजन को एक सही desktop app में लेकर आता है।**

- **तेज़।** scrcpy वाली ही low-latency pipeline: USB पर लगभग 35 ms, 120 fps तक 1080p, hardware decoding।
- **फोन पर कुछ नहीं।** न app, न root, न अकाउंट। बस USB debugging चालू करनी है।
- **सब कुछ एक क्लिक में।** command-line flags की जगह QR कोड से wireless pairing, drag-and-drop फ़ाइलें, रिकॉर्डिंग, key mapping और presets।
- **फ्री और ओपन सोर्स (MIT)।** न watermark, न time limit, न paid प्लान। ऑफ़लाइन चलता है।

<a id="features"></a>
## फीचर्स

<table>
<tr>
<td width="50%" valign="top">

### Low-latency mirroring और पूरा कंट्रोल
अपना फोन PC पर real time में देखें और **माउस और कीबोर्ड** से चलाएं: क्लिक करें तो tap, scroll, drag, असली कीबोर्ड से टाइप, और दोनों तरफ़ copy-paste। एक floating dock में Home, Back, Recents, volume, rotate और screenshot मिलते हैं, हर एक का shortcut भी है (<kbd>Alt</kbd> + <kbd>H</kbd>, <kbd>Alt</kbd> + <kbd>B</kbd> वगैरह)। Android 11 और नए वर्ज़न पर फोन का **ऑडियो भी PC पर आता है**।

</td>
<td width="50%"><img src="assets/screenshots/android-screen-mirroring-pc.png" alt="Phoneport Windows PC पर Android फोन mirror कर रहा है, साथ में control dock, file drop कार्ड और 120 fps, 34 ms के stats"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/wireless-pairing-qr.png" alt="Wireless Android mirroring: QR कोड या छह अंकों वाले pairing code से Wi-Fi पर फोन pair करें"></td>
<td width="50%" valign="top">

### QR कोड से wireless pairing
अब `adb pair` और port नंबरों का झंझट नहीं। फोन में *Wireless debugging* खोलें, स्क्रीन पर दिख रहा QR कोड स्कैन करें, और Phoneport कनेक्ट होकर डिवाइस याद रख लेता है। अगर कैमरा इस्तेमाल करना आसान न हो, तो छह अंकों वाला pairing code और आपके नेटवर्क पर मिले फोनों की लिस्ट भी मौजूद है। Android 11 और नए वर्ज़न पर काम करता है।

</td>
</tr>
<tr>
<td width="50%" valign="top">

### फ़ाइलें drag and drop करें, APK install करें
mirror पर **APK** छोड़ें तो वह install हो जाता है, कोई दूसरी फ़ाइल छोड़ें तो वह `Download` में कॉपी हो जाती है। प्रोग्रेस फोन की स्क्रीन पर ही दिखता है, और कई फ़ाइलें queue में डाली जा सकती हैं। बिल्ड टेस्ट करने और apps sideload करने के लिए बढ़िया, बार-बार केबल लगाने-निकालने की ज़रूरत नहीं।

</td>
<td width="50%"><img src="assets/gifs/drag-drop-apk-install.gif" alt="PC से APK फ़ाइल को mirror हो रहे Android फोन पर drag करें और वह progress ring के साथ install हो जाती है"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/game-keymap-overlay.gif" alt="PC पर कीबोर्ड और माउस से मोबाइल गेम खेलें: WASD, Space और माउस aim स्क्रीन के touch controls पर map किए गए"></td>
<td width="50%" valign="top">

### मोबाइल गेम्स के लिए कीबोर्ड और माउस
keys को स्क्रीन के controls पर map करें: **WASD** joystick पर, **Space** jump के लिए, **माउस** aim और fire के लिए। key chips को गेम के ऊपर drag करके रखें, हर गेम के लिए एक profile save करें और एक क्लिक में switch करें। <kbd>Alt</kbd> दबाने से माउस छूट जाता है।

</td>
</tr>
<tr>
<td width="50%" valign="top">

### एक साथ कई डिवाइस
कई फोन साथ-साथ mirror करें, हर एक का अपना quality preset और कनेक्शन (USB या Wi-Fi)। **Type on all** एक ही टेक्स्ट और keys सभी डिवाइस पर एक साथ भेजता है, जो QA, app testing और कई फोन एक साथ सेट अप करने में काम आता है।

</td>
<td width="50%"><img src="assets/screenshots/multi-device-mirroring.png" alt="एक PC पर एक साथ कई Android फोन mirror करें और सब पर एक साथ टाइप करें"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/screen-recording.gif" alt="PC से Android स्क्रीन को ऑडियो के साथ रिकॉर्ड करें और MP4 फ़ाइल के रूप में save करें"></td>
<td width="50%" valign="top">

### स्क्रीन रिकॉर्डिंग और screenshots
एक क्लिक में फोन की स्क्रीन **ऑडियो के साथ** MP4 या MKV में रिकॉर्ड करें (<kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd>), बिना किसी recorder app के और बिना फोन के status bar में रिकॉर्डिंग indicator के। Screenshots full resolution में save होते हैं।

</td>
</tr>
<tr>
<td width="50%" valign="top">

### फोन को webcam या दूसरी स्क्रीन की तरह इस्तेमाल करें
फोन के कैमरे को **Phoneport Camera** बनाएं, यानी OBS, Zoom, Google Meet, Teams और Discord के लिए एक virtual webcam (Android 12 और नया)। या फोन पर एक **virtual display** खोलें और उसमें apps चलाएं, जबकि फोन की अपनी स्क्रीन खाली रहती है।

</td>
<td width="50%"><img src="assets/screenshots/phone-as-webcam.png" alt="OBS, Zoom और Google Meet के लिए Android फोन को PC पर webcam की तरह इस्तेमाल करें"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/settings-low-latency.png" alt="Phoneport stream settings: low latency, balanced और quality presets, H.264, H.265 और AV1 codecs, bitrate और frame rate"></td>
<td width="50%" valign="top">

### flags की जगह presets
**Low latency**, **Balanced** या **Quality** चुनें, या codec (H.264, H.265, AV1), bitrate, frame rate और audio source खुद सेट करें। हर डिवाइस अपनी settings अलग रखता है। दूसरे ऑप्शन: mirroring के दौरान फोन की स्क्रीन बंद रखना, फोन को जगाए रखना, clipboard sync, always on top, full screen।

</td>
</tr>
</table>

<a id="screenshots"></a>
## स्क्रीनशॉट

<table>
<tr>
<td><img src="assets/screenshots/android-screen-mirroring-pc.png" alt="PC पर Android screen mirroring"></td>
<td><img src="assets/screenshots/multi-device-mirroring.png" alt="कई डिवाइस की Android mirroring"></td>
<td><img src="assets/screenshots/wireless-pairing-qr.png" alt="QR कोड से wireless pairing"></td>
</tr>
<tr>
<td align="center"><sub><b>Mirror</b>: माउस और कीबोर्ड से कंट्रोल</sub></td>
<td align="center"><sub><b>Devices</b>: सब पर एक साथ टाइप करें</sub></td>
<td align="center"><sub><b>Pair</b>: Wi-Fi पर QR कोड</sub></td>
</tr>
<tr>
<td><img src="assets/screenshots/game-keymapping-keyboard-mouse.png" alt="कीबोर्ड और माउस से गेम key mapping"></td>
<td><img src="assets/screenshots/phone-as-webcam.png" alt="फोन को webcam बनाएं"></td>
<td><img src="assets/screenshots/settings-low-latency.png" alt="Low-latency stream settings"></td>
</tr>
<tr>
<td align="center"><sub><b>Keymap</b>: PC पर मोबाइल गेम खेलें</sub></td>
<td align="center"><sub><b>Camera</b>: फोन बना webcam</sub></td>
<td align="center"><sub><b>Settings</b>: presets और codecs</sub></td>
</tr>
</table>

<a id="download--install"></a>
## डाउनलोड और इंस्टॉल

| OS | पैकेज | कमांड / लिंक |
|---|---|---|
| **Windows 10 / 11** (x64, ARM64) | Installer `.exe` · Portable `.zip` | [Phoneport-Setup-1.0.0-x64.exe](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest) |
| | winget | `winget install Phoneport.Phoneport` |
| | Scoop | `scoop bucket add extras && scoop install phoneport` |
| **macOS 12+** (Apple Silicon और Intel) | Universal `.dmg` | [Phoneport-1.0.0-universal.dmg](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest) |
| | Homebrew | `brew install --cask phoneport` |
| **Linux** (x86_64, arm64) | AppImage · `.deb` · Flatpak | [Phoneport-1.0.0-x86_64.AppImage](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest) · `flatpak install flathub app.phoneport.Phoneport` |

`adb` (platform-tools 35) और scrcpy server साथ में आते हैं। अगर आपके `PATH` में पहले से `adb` है, तो Phoneport उसे भी इस्तेमाल कर सकता है (*Settings → About*)।

**ज़रूरतें**

| | कम से कम | नोट्स |
|---|---|---|
| फोन | Android 5.0 (API 21) | USB debugging चालू हो। Root नहीं चाहिए। |
| ऑडियो forwarding | Android 11 | Playback या माइक्रोफ़ोन source |
| QR से wireless pairing | Android 11 | Android 5–10: एक बार USB से कनेक्ट करें, फिर Wi-Fi पर switch करें |
| कैमरा as webcam | Android 12 | |
| Virtual display | Android 10 | |
| कंप्यूटर | Windows 10, macOS 12, Ubuntu 22.04 या इसी तरह का | H.264 decoding वाला कोई भी GPU; सबसे कम latency के लिए H.265 / AV1 को hardware support चाहिए |

> हर रिलीज़ signed होती है और उसके साथ SHA-256 checksums आते हैं। सिर्फ़ [GitHub Releases](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases) से ही डाउनलोड करें।

<a id="quick-start-2-minutes"></a>
## क्विक स्टार्ट (2 मिनट)

1. फोन पर **USB debugging चालू करें**: *Settings → About phone* → *Build number* पर सात बार tap करें → *Settings → System → Developer options* → *USB debugging*।
2. **फोन को केबल से जोड़ें** और "Allow USB debugging?" वाले prompt पर *Allow* पर tap करें (*Always allow from this computer* पर टिक करें)।
3. **Phoneport खोलें।** फोन device bar में दिखेगा और mirroring शुरू हो जाएगी। क्लिक करें तो tap, टाइप करें तो टाइप।

<details>
<summary><b>इसकी जगह Wi-Fi से कनेक्ट करें</b></summary>

1. फोन और कंप्यूटर एक ही नेटवर्क पर हों; Android 11 या नया।
2. Phoneport → *Pair* → *QR code*।
3. फोन पर: *Developer options → Wireless debugging → Pair device with QR code*, और कोड स्कैन करें। हो गया; अगली बार फोन अपने-आप दोबारा कनेक्ट हो जाएगा।

Android 10 और पुराने वर्ज़न पर, एक बार USB से कनेक्ट करें और device menu में *Switch to Wi-Fi* चुनें।
</details>

<details>
<summary><b>फोन detect नहीं हो रहा</b></summary>

- सिर्फ़ चार्जिंग वाली केबल नहीं, बल्कि data केबल इस्तेमाल करें, और दूसरा USB पोर्ट आज़माएं।
- फोन अनलॉक करें और "Allow USB debugging?" वाला prompt देखें।
- Windows: अगर Device Manager में डिवाइस *Unknown* दिख रहा है, तो अपने फोन कंपनी का USB driver install करें।
- Samsung और Xiaomi के लिए नोट्स [FAQ](#faq) में देखें।
</details>

<a id="phoneport-vs-scrcpy-vysor-airdroid-cast-apowermirror-phone-link-qtscrcpy"></a>
## Phoneport बनाम scrcpy, Vysor, AirDroid Cast, ApowerMirror, Phone Link, QtScrcpy

| | **Phoneport** | scrcpy | Vysor | AirDroid Cast | ApowerMirror | Phone Link | QtScrcpy |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| कीमत | **फ्री (MIT)** | फ्री | Freemium | Freemium | Freemium | फ्री | फ्री |
| ग्राफ़िकल app | ✓ | command line | ✓ | ✓ | ✓ | ✓ | ✓ |
| फोन पर कुछ install नहीं करना | ✓ | ✓ | — | — | — | — | ✓ |
| फ्री में 1080p+ और high frame rate | ✓ | ✓ | paid | paid | paid | — | ✓ |
| ऑडियो forwarding | ✓ | ✓ | paid | ✓ | ✓ | आंशिक | — |
| QR कोड से wireless pairing | ✓ | manual | paid | ✓ | ✓ | ✓ | manual |
| एक साथ कई डिवाइस | ✓ | ✓ | ✓ | paid | आंशिक | — | ✓ |
| गेम्स के लिए key mapping | ✓ | — | — | — | आंशिक | — | ✓ |
| Drag and drop से APK install | ✓ | ✓ | ✓ | — | — | — | ✓ |
| स्क्रीन रिकॉर्डिंग | ✓ | ✓ | — | ✓ | ✓ | — | ✓ |
| फोन as webcam | ✓ | सिर्फ़ Linux | — | — | — | Windows 11 | — |
| ओपन सोर्स | ✓ | ✓ | — | — | — | — | ✓ |
| Windows, macOS और Linux | ✓ | ✓ | ✓ | Win, Mac | Win, Mac | Windows | ✓ |

**फ्री Vysor alternative ढूंढ रहे हैं?** Phoneport, Vysor, AirDroid Cast, ApowerMirror और Phone Link का एक फ्री, ओपन-सोर्स विकल्प है, और scrcpy का ग्राफ़िकल front end भी, उतनी ही स्पीड के साथ।

<sub>तुलना v1.0.0 के समय सार्वजनिक रूप से उपलब्ध जानकारी पर आधारित है। Trademarks उनके मालिकों के हैं। कोई गलती मिली? [Issue खोलें](https://github.com/manemaidinferno/phoneport-scrcpy-gui/issues)।</sub>

<a id="use-cases"></a>
## इस्तेमाल के तरीके

### बिना app install किए फोन को लैपटॉप पर mirror करें
Phoneport फोन से `adb` के ज़रिए बात करता है, वही चैनल जो Android Studio इस्तेमाल करता है। Play Store से कुछ भी install नहीं होता और डिस्कनेक्ट करने के बाद कुछ भी चलता नहीं रहता: scrcpy server एक temporary फ़ोल्डर में कॉपी होता है और session खत्म होने पर हटा दिया जाता है।

### बिना root के Android screen mirroring
Mirroring, कंट्रोल, ऑडियो, रिकॉर्डिंग और file transfer, सब कुछ USB debugging चालू वाले stock फोन पर काम करता है। Root की कभी ज़रूरत नहीं।

### PC पर कीबोर्ड और माउस से मोबाइल गेम खेलें
हर गेम के लिए एक बार key map बना लें, PC की बड़ी स्क्रीन का फ़ायदा उठाएं और cast के मुकाबले कम input lag पाएं। Android 11 और नए वर्ज़न पर असली gamepads भी pass through होते हैं।

### फोन को webcam की तरह इस्तेमाल करें
आजकल के फोन का कैमरा ज़्यादातर लैपटॉप webcams से बेहतर होता है। OBS, Zoom, Google Meet, Teams या Discord में *Phoneport Camera* चुनें और app से लेंस बदलें।

### Wireless Android mirroring
एक बार QR कोड से pair करें, फिर जब भी दोनों डिवाइस एक ही नेटवर्क पर हों, फोन Wi-Fi पर अपने-आप कनेक्ट हो जाता है। 5 GHz Wi-Fi पर लगभग 40–60 ms latency मिलती है।

### डेवलपर्स और QA टेस्टर्स के लिए
चार टेस्ट फोन mirror करें, सब पर एक जैसा input टाइप करें, नया APK window पर छोड़कर install करें और bug को ऑडियो के साथ रिकॉर्ड करें। Phoneport हर डिवाइस का serial, Android वर्ज़न और कनेक्शन दिखाता है।

### प्रेज़ेंटेशन, डेमो और सपोर्ट
किसी app को projector पर या video call में दिखाएं, और फोन की स्क्रीन बंद रखें ताकि बैटरी बचे और डिवाइस पर notifications न दिखें।

<a id="faq"></a>
## FAQ

<details>
<summary><b>क्या Phoneport सुरक्षित है?</b></summary>

हाँ। Phoneport आपके कंप्यूटर पर चलता है और फोन से Android के अपने debugging bridge (`adb`) के ज़रिए बात करता है। कुछ भी upload नहीं होता, न कोई अकाउंट है, न telemetry। Wireless कनेक्शन Android की encrypted wireless debugging इस्तेमाल करते हैं। कोड ओपन सोर्स है और हर रिलीज़ signed है।
</details>

<details>
<summary><b>क्या root चाहिए?</b></summary>

नहीं। हर फीचर stock, non-rooted फोन पर काम करता है। आपको बस Developer options में USB debugging चालू करनी है।
</details>

<details>
<summary><b>क्या फोन पर कोई app install करना पड़ेगा?</b></summary>

नहीं। कनेक्ट करते समय Phoneport `adb` के ज़रिए एक छोटा server (scrcpy server) एक temporary फ़ोल्डर में भेजता है और बाद में उसे हटा देता है। आपकी app list में कुछ नहीं दिखता।
</details>

<details>
<summary><b>Latency कितनी है?</b></summary>

Low latency preset के साथ USB पर लगभग 30–40 ms, 5 GHz Wi-Fi पर 40–60 ms। mirror के नीचे वाला stats pill लाइव नंबर दिखाता है। कम resolution, H.264 और USB 3 पोर्ट से सबसे कम latency मिलती है।
</details>

<details>
<summary><b>Wi-Fi या USB: कौन-सा इस्तेमाल करूं?</b></summary>

सबसे कम latency और सबसे ज़्यादा bitrate के लिए USB, और इससे फोन चार्ज भी होता है। घूमने-फिरने की आज़ादी के लिए Wi-Fi; 5 GHz इस्तेमाल करें और router पास रखें। दोनों को मिला भी सकते हैं: एक फोन USB पर, दूसरा Wi-Fi पर।
</details>

<details>
<summary><b>क्या ऑडियो भी PC पर आता है?</b></summary>

हाँ, Android 11 और नए वर्ज़न पर। फोन पर जो चल रहा है वह सुनने के लिए *Playback* चुनें, या फोन का माइक capture करने के लिए *Microphone*। Android 10 और पुराने वर्ज़न पर वीडियो काम करता है लेकिन ऑडियो फोन पर ही रहता है।
</details>

<details>
<summary><b>USB debugging कैसे चालू करें?</b></summary>

*Settings → About phone* → *Build number* पर सात बार tap करें जब तक "You are now a developer" न दिखे। फिर *Settings → System → Developer options* → *USB debugging* चालू करें। केबल लगाने पर फोन पर *Allow* पर tap करें।
</details>

<details>
<summary><b>Samsung: USB debugging ग्रे है या फोन detect नहीं हो रहा</b></summary>

One UI 6 और नए वर्ज़न पर *Settings → Security and privacy → Auto Blocker* बंद करें; यह USB commands को block करता है। अगर फोन सिर्फ़ चार्ज हो रहा है, तो notification shade नीचे खींचें और USB को *Transferring files* पर सेट करें। Windows पर Samsung का USB driver install करें।
</details>

<details>
<summary><b>Xiaomi, Redmi, POCO: mirror चल रहा है लेकिन क्लिक और टाइपिंग से कुछ नहीं होता</b></summary>

*Developer options* में *USB debugging (Security settings)* भी चालू करें। इसे चालू करने के लिए MIUI और HyperOS आपसे Mi अकाउंट में sign in करने और SIM कार्ड डालने को कह सकते हैं। OPPO, realme और OnePlus (ColorOS) पर Developer options में *Disable permission monitoring* चालू करें।
</details>

<details>
<summary><b>क्या कीबोर्ड और माउस से गेम खेल सकते हैं? क्या ban हो सकता है?</b></summary>

हाँ, Keymap स्क्रीन से। Phoneport आम touch events भेजता है, बिल्कुल आपकी उंगली की तरह, और गेम में कोई बदलाव नहीं करता। कुछ competitive गेम्स अपनी terms में किसी भी तरह की input mapping को मना करते हैं, इसलिए जो गेम आप खेलते हैं उसके नियम ज़रूर देख लें।
</details>

<details>
<summary><b>क्या मैं अपने फोन को webcam बना सकता हूँ?</b></summary>

हाँ, Android 12 और नए वर्ज़न पर। *Camera → Webcam* खोलें और अपनी video app में *Phoneport Camera* चुनें। यह Windows और macOS पर OBS, Zoom, Google Meet, Teams और Discord में काम करता है, और Linux पर v4l2loopback के ज़रिए।
</details>

<details>
<summary><b>क्या Phoneport एक फ्री Vysor alternative है?</b></summary>

हाँ। Phoneport Vysor के मुख्य फीचर्स (mirroring, कंट्रोल, wireless, file drop) फ्री में देता है, full resolution, high frame rate और ऑडियो के साथ, और फोन पर कोई app install किए बिना।
</details>

<a id="roadmap"></a>
## रोडमैप

- [x] Low-latency mirroring और कंट्रोल (scrcpy 3.1 इंजन)
- [x] QR कोड और pairing code से wireless pairing
- [x] Type on all के साथ multi-device wall
- [x] गेम key mapping profiles
- [x] कैमरा as webcam और virtual display
- [ ] Gamepad mapping editor
- [ ] लोकप्रिय गेम्स के लिए शेयर किए गए key-map profiles
- [ ] Automation: कई डिवाइस पर input रिकॉर्ड और replay करें
- [ ] फोन के storage के लिए file browser
- [ ] दूसरे नेटवर्क पर मौजूद फोन का remote access

[Discussions](https://github.com/manemaidinferno/phoneport-scrcpy-gui/discussions) में फीचर्स के लिए वोट करें।

<a id="built-with"></a>
## किससे बना है

<p>
<img src="https://img.shields.io/badge/scrcpy-3.1%20server-243052?style=flat-square&labelColor=121a2e&logo=android&logoColor=eef1f8" alt="scrcpy server">
<img src="https://img.shields.io/badge/Rust-core-243052?style=flat-square&labelColor=121a2e&logo=rust&logoColor=eef1f8" alt="Rust">
<img src="https://img.shields.io/badge/Tauri-2-243052?style=flat-square&labelColor=121a2e&logo=tauri&logoColor=eef1f8" alt="Tauri">
<img src="https://img.shields.io/badge/React-UI-243052?style=flat-square&labelColor=121a2e&logo=react&logoColor=eef1f8" alt="React">
<img src="https://img.shields.io/badge/FFmpeg-decoding-243052?style=flat-square&labelColor=121a2e&logo=ffmpeg&logoColor=eef1f8" alt="FFmpeg">
<img src="https://img.shields.io/badge/adb-platform--tools%2035-243052?style=flat-square&labelColor=121a2e&logo=android&logoColor=eef1f8" alt="Android platform-tools">
</p>

UI design का source [``](design notes) में है। इस README के सभी screenshots और GIF उसी से render किए गए हैं।

<a id="contributing"></a>
## योगदान करें

Bug reports, key-map profiles, अनुवाद और कोड, सबका स्वागत है। [CONTRIBUTING.md](CONTRIBUTING.md) पढ़ें, कोई [`good first issue`](https://github.com/manemaidinferno/phoneport-scrcpy-gui/labels/good%20first%20issue) चुनें और [Discord](https://github.com/DISCORD_INVITE) पर हमसे जुड़ें।

<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/graphs/contributors"><img src="https://contrib.rocks/image?repo=manemaidinferno/phoneport-scrcpy-gui" alt="Phoneport के contributors"></a>

### Star history

<a href="https://star-history.com/#manemaidinferno/phoneport-scrcpy-gui&Date">
  <img src="https://api.star-history.com/svg?repos=manemaidinferno/phoneport-scrcpy-gui&type=Date&theme=dark" alt="Phoneport का star history चार्ट" width="600">
</a>

<a id="license--credits"></a>
## लाइसेंस और क्रेडिट

Phoneport [MIT License](LICENSE) के तहत जारी किया गया है।

Phoneport, Genymobile और Romain Vimont के [scrcpy](https://github.com/Genymobile/scrcpy) पर बना है, जो Apache License 2.0 के तहत लाइसेंस्ड है। Phoneport के साथ आने वाली scrcpy server binary में कोई बदलाव नहीं किया गया है, और उसका लाइसेंस और notice हर रिलीज़ में शामिल हैं (`licenses/scrcpy-LICENSE.txt`)। scrcpy के लेखकों और contributors का धन्यवाद। Phoneport एक स्वतंत्र प्रोजेक्ट है और Genymobile से जुड़ा हुआ नहीं है, न ही Genymobile ने इसका समर्थन किया है।

Android, Google LLC का trademark है। अन्य product names उनके मालिकों के trademarks हैं।

---

<div align="center">

**अगर Phoneport आपके काम का है, तो repo को star दें। इससे दूसरे लोगों को एक फ्री scrcpy GUI ढूंढने में मदद मिलती है।**

<sub>Keywords: scrcpy GUI · फोन को PC पर mirror करें · मोबाइल स्क्रीन लैपटॉप पर कैसे दिखाएं · PC से Android कंट्रोल करें · Android screen mirroring for PC · फ्री Vysor alternative · बिना app फोन को लैपटॉप पर mirror करें · बिना root screen mirroring · wireless screen mirroring · PC पर कीबोर्ड से मोबाइल गेम कैसे खेलें · फोन को webcam कैसे बनाएं</sub>

</div>
