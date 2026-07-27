<div align="center">

<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Phoneport — scrcpy GUI ฟรีสำหรับ mirror หน้าจอและควบคุม Android บน Windows, macOS และ Linux">
</a>

<h1>Phoneport — scrcpy GUI ฟรี สำหรับ mirror หน้าจอ Android บน Windows, macOS และ Linux</h1>

<p>
<b>Mirror หน้าจอ Android ขึ้นคอม</b> แล้ว<b>ควบคุมด้วยคีย์บอร์ดและเมาส์</b>ได้เลย: ความหน่วงราว 35 ms ภาพลื่นสูงสุด 120 fps มีเสียง อัดหน้าจอได้ จับคู่ไร้สายด้วย QR code และลากไฟล์ APK มาวางเพื่อติดตั้งได้<br>
สร้างบนเอนจินโอเพนซอร์ส scrcpy ไม่ต้อง root ไม่ต้องลงแอปอะไรในมือถือ ไม่ต้องสมัครบัญชี ไม่มีโฆษณา
</p>

<p>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest"><img src="https://img.shields.io/github/v/release/manemaidinferno/phoneport-scrcpy-gui?style=flat-square&labelColor=121a2e&color=4f7dff&label=release" alt="Phoneport เวอร์ชันล่าสุด"></a>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/stargazers"><img src="https://img.shields.io/github/stars/manemaidinferno/phoneport-scrcpy-gui?style=flat-square&labelColor=121a2e&color=243052" alt="จำนวนดาวบน GitHub"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-243052?style=flat-square&labelColor=121a2e" alt="สัญญาอนุญาต MIT"></a>
<img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-243052?style=flat-square&labelColor=121a2e" alt="Windows, macOS, Linux">
<img src="https://img.shields.io/badge/Android-5.0%2B-243052?style=flat-square&labelColor=121a2e&logo=android&logoColor=eef1f8" alt="Android 5.0 ขึ้นไป">
<a href="https://github.com/DISCORD_INVITE"><img src="https://img.shields.io/discord/?style=flat-square&labelColor=121a2e&color=243052&label=discord&logo=discord&logoColor=eef1f8" alt="เข้าร่วม Discord ของ Phoneport"></a>
</p>

<p>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest/download/phoneport-scrcpy-gui.zip"><img src="https://img.shields.io/badge/Download%20for-Windows-4f7dff?style=for-the-badge&labelColor=121a2e&logo=windows&logoColor=white" alt="ดาวน์โหลด Phoneport โปรแกรม mirror หน้าจอ Android สำหรับ Windows" height="38"></a>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest/download/phoneport-scrcpy-gui.zip"><img src="https://img.shields.io/badge/Download%20for-macOS-1a2440?style=for-the-badge&labelColor=121a2e&logo=apple&logoColor=white" alt="ดาวน์โหลด Phoneport โปรแกรม mirror หน้าจอ Android สำหรับ macOS" height="38"></a>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest/download/phoneport-scrcpy-gui.zip"><img src="https://img.shields.io/badge/Download%20for-Linux-1a2440?style=for-the-badge&labelColor=121a2e&logo=linux&logoColor=white" alt="ดาวน์โหลด Phoneport โปรแกรม mirror หน้าจอ Android สำหรับ Linux" height="38"></a>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <b>ไทย</b> &nbsp;|&nbsp;
<a href="#features">ฟีเจอร์</a> ·
<a href="#download--install">ติดตั้ง</a> ·
<a href="#phoneport-vs-scrcpy-vysor-airdroid-cast-apowermirror-phone-link-qtscrcpy">เปรียบเทียบ</a> ·
<a href="#faq">คำถามที่พบบ่อย</a>
</p>

<img src="assets/gifs/wireless-qr-connect.gif" width="92%" alt="เดโม Phoneport: จับคู่มือถือ Android ผ่าน Wi-Fi ด้วยการสแกน QR code แล้วหน้าจอมือถือก็ขึ้นมาแสดงบนคอม">

</div>

Phoneport คือ scrcpy GUI แบบโอเพนซอร์สที่ใช้ได้ฟรีบน Windows, macOS และ Linux ใช้ mirror (สะท้อน) หน้าจอมือถือ Android ขึ้นคอม และควบคุมมือถือด้วยคีย์บอร์ดและเมาส์ได้

<a id="at-a-glance"></a>
## ภาพรวมโดยย่อ

| | **Phoneport** |
|---|---|
| คืออะไร | แอปเดสก์ท็อป (scrcpy GUI) สำหรับ mirror หน้าจอและควบคุม Android จากคอมพิวเตอร์ |
| ราคา | ฟรี: ไม่มีลายน้ำ ไม่จำกัดเวลา ไม่มีแพ็กเกจเสียเงิน |
| สัญญาอนุญาต | MIT · มาพร้อม scrcpy server ที่ไม่ได้ดัดแปลง (Apache-2.0) |
| แพลตฟอร์ม | Windows 10 / 11 (x64, ARM64) · macOS 12+ · Linux (x86_64, arm64) · มือถือ: Android 5.0+ |
| ใช้งานออฟไลน์ / ข้อมูล | ได้ ทำงานบนคอมของคุณผ่าน `adb` ไม่อัปโหลดอะไร ไม่ต้องมีบัญชี ไม่มี telemetry |
| ฝั่งมือถือ | ไม่ต้อง root และไม่ต้องลงแอป: scrcpy server จะถูกคัดลอกไปไว้ในโฟลเดอร์ชั่วคราว และถูกลบออกเมื่อจบ session |
| ฟีเจอร์หลัก | Mirror หน้าจอที่ความหน่วง ~35 ms และสูงสุด 120 fps · เสียง · จับคู่ไร้สายด้วย QR · ลาก APK มาวางเพื่อติดตั้ง · อัดหน้าจอ · แมปปุ่มสำหรับเล่นเกม · ใช้มือถือเป็นเว็บแคม · ต่อหลายเครื่องพร้อมกัน |
| ใช้แทน | Vysor, AirDroid Cast, ApowerMirror, Phone Link และเป็นหน้าตาแบบกราฟิก (GUI) ให้ scrcpy |
| เวอร์ชัน | 1.0.0 (เอนจิน scrcpy 3.1) |

---

<a id="table-of-contents"></a>
## สารบัญ

- [ทำไมต้อง Phoneport?](#why-phoneport)
- [ฟีเจอร์](#features)
- [ภาพหน้าจอ](#screenshots)
- [ดาวน์โหลดและติดตั้ง](#download--install)
- [เริ่มใช้งานใน 2 นาที](#quick-start-2-minutes)
- [Phoneport เทียบกับ scrcpy, Vysor, AirDroid Cast, ApowerMirror, Phone Link, QtScrcpy](#phoneport-vs-scrcpy-vysor-airdroid-cast-apowermirror-phone-link-qtscrcpy)
- [ตัวอย่างการใช้งาน](#use-cases)
- [คำถามที่พบบ่อย (FAQ)](#faq)
- [โรดแมป](#roadmap)
- [เทคโนโลยีที่ใช้](#built-with)
- [ร่วมพัฒนา](#contributing)
- [สัญญาอนุญาตและเครดิต](#license--credits)

<a id="why-phoneport"></a>
## ทำไมต้อง Phoneport?

scrcpy เป็นวิธี mirror หน้าจอ Android ขึ้นคอมที่เร็วที่สุด แต่เป็นเครื่องมือแบบ command line ส่วนตัวเลือกอื่นที่ใช้ง่ายกว่าก็ต้องลงแอปในมือถือ จำกัดความละเอียดในเวอร์ชันฟรี หรือไม่ก็ต้องสมัครบัญชี **Phoneport นำเอนจินของ scrcpy มาใส่ไว้ในแอปเดสก์ท็อปเต็มรูปแบบ**

- **เร็ว** ใช้ pipeline ความหน่วงต่ำแบบเดียวกับ scrcpy: ประมาณ 35 ms ผ่าน USB, 1080p สูงสุด 120 fps และถอดรหัสด้วยฮาร์ดแวร์ (hardware decoding)
- **ไม่ต้องลงอะไรในมือถือ** ไม่มีแอป ไม่ต้อง root ไม่ต้องมีบัญชี สิ่งเดียวที่ต้องเปิดคือ USB debugging
- **ทุกอย่างทำได้ด้วยการคลิก** จับคู่ไร้สายด้วย QR code ลากไฟล์มาวาง อัดหน้าจอ แมปปุ่ม และใช้พรีเซ็ตแทนการพิมพ์ flag ใน command line
- **ฟรีและโอเพนซอร์ส (MIT)** ไม่มีลายน้ำ ไม่จำกัดเวลา ไม่มีแพ็กเกจเสียเงิน และใช้งานออฟไลน์ได้

<a id="features"></a>
## ฟีเจอร์

<table>
<tr>
<td width="50%" valign="top">

### Mirror หน้าจอแบบความหน่วงต่ำ และควบคุมได้เต็มรูปแบบ
เห็นหน้าจอมือถือบนคอมแบบเรียลไทม์ และใช้งานด้วย**เมาส์และคีย์บอร์ด**ได้เลย: คลิกแทนการแตะ เลื่อน ลาก พิมพ์ด้วยคีย์บอร์ดจริง และ copy/paste ได้ทั้งสองทาง มี dock ลอยให้กด Home, Back, Recents, ปรับเสียง, หมุนจอ และแคปหน้าจอ โดยแต่ละปุ่มมีคีย์ลัดของตัวเอง (<kbd>Alt</kbd> + <kbd>H</kbd>, <kbd>Alt</kbd> + <kbd>B</kbd> เป็นต้น) และบน Android 11 ขึ้นไป **เสียงจากมือถือจะถูกส่งมาออกที่คอมด้วย**

</td>
<td width="50%"><img src="assets/screenshots/android-screen-mirroring-pc.png" alt="Phoneport กำลัง mirror หน้าจอมือถือ Android บนคอม Windows พร้อม dock ควบคุม การ์ดสำหรับวางไฟล์ และสถิติ 120 fps, 34 ms"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/wireless-pairing-qr.png" alt="Mirror หน้าจอ Android แบบไร้สาย: จับคู่มือถือผ่าน Wi-Fi ด้วย QR code หรือรหัสจับคู่ 6 หลัก"></td>
<td width="50%" valign="top">

### จับคู่ไร้สายด้วย QR code
ไม่ต้องพิมพ์ `adb pair` กับเลข port อีกต่อไป แค่เปิด *Wireless debugging* บนมือถือ สแกน QR code บนจอ แล้ว Phoneport จะเชื่อมต่อและจำเครื่องนั้นไว้ให้ ถ้าไม่สะดวกใช้กล้อง ก็มีรหัสจับคู่ 6 หลักและรายชื่อมือถือที่เจอในเครือข่ายให้เลือกแทน ใช้ได้กับ Android 11 ขึ้นไป

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ลากไฟล์มาวาง ติดตั้ง APK ได้เลย
ลากไฟล์ **APK** มาวางบนหน้าต่าง mirror เพื่อติดตั้ง หรือลากไฟล์อื่นมาวางเพื่อคัดลอกไปไว้ที่ `Download` ความคืบหน้าจะแสดงบนหน้าจอมือถือเลย และเข้าคิวได้ทีละหลายไฟล์ สะดวกมากเวลาทดสอบ build หรือ sideload แอป โดยไม่ต้องวุ่นกับการเสียบสายย้ายไฟล์

</td>
<td width="50%"><img src="assets/gifs/drag-drop-apk-install.gif" alt="ลากไฟล์ APK จากคอมไปวางบนหน้าจอมือถือ Android ที่ mirror อยู่ แล้วแอปจะถูกติดตั้งพร้อมวงแหวนแสดงความคืบหน้า"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/game-keymap-overlay.gif" alt="เล่นเกมมือถือบนคอมด้วยคีย์บอร์ดและเมาส์: แมป WASD, Space และการเล็งด้วยเมาส์เข้ากับปุ่มสัมผัสบนจอ"></td>
<td width="50%" valign="top">

### คีย์บอร์ดและเมาส์สำหรับเกมมือถือ
แมปปุ่มเข้ากับปุ่มควบคุมบนจอ: **WASD** แทนจอยสติ๊ก **Space** กระโดด และ**เมาส์**ใช้เล็งกับยิง วางป้ายปุ่มได้ด้วยการลากไปไว้บนหน้าจอเกม เซฟโปรไฟล์แยกเกมละชุด แล้วสลับได้ในคลิกเดียว กด <kbd>Alt</kbd> เพื่อปล่อยเมาส์ออกจากเกม

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ต่อหลายเครื่องพร้อมกัน
Mirror มือถือหลายเครื่องเรียงกันบนจอ โดยแต่ละเครื่องมีพรีเซ็ตคุณภาพและการเชื่อมต่อ (USB หรือ Wi-Fi) ของตัวเอง **Type on all** จะส่งข้อความและปุ่มเดียวกันไปยังทุกเครื่องพร้อมกัน เหมาะกับงาน QA การเทสต์แอป และการตั้งค่ามือถือทีละหลายเครื่อง

</td>
<td width="50%"><img src="assets/screenshots/multi-device-mirroring.png" alt="Mirror มือถือ Android หลายเครื่องพร้อมกันบนคอมเครื่องเดียว และพิมพ์ลงทุกเครื่องได้ในคราวเดียว"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/screen-recording.gif" alt="อัดหน้าจอ Android พร้อมเสียงจากบนคอม แล้วเซฟเป็นไฟล์ MP4"></td>
<td width="50%" valign="top">

### อัดหน้าจอและแคปหน้าจอ
อัดหน้าจอมือถือ**พร้อมเสียง**เป็นไฟล์ MP4 หรือ MKV ได้ในคลิกเดียว (<kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd>) ไม่ต้องลงแอปอัดหน้าจอ และไม่มีไอคอนแจ้งว่ากำลังอัดขึ้นบน status bar ของมือถือ ส่วนภาพแคปหน้าจอจะเซฟที่ความละเอียดเต็ม

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ใช้มือถือเป็นเว็บแคม หรือเป็นจอที่สอง
เปลี่ยนกล้องมือถือให้เป็น **Phoneport Camera** เว็บแคมเสมือนสำหรับ OBS, Zoom, Google Meet, Teams และ Discord (Android 12 ขึ้นไป) หรือจะเปิด **virtual display** บนมือถือแล้วรันแอปในนั้น โดยที่หน้าจอจริงของมือถือยังว่างให้ใช้งานอย่างอื่นได้

</td>
<td width="50%"><img src="assets/screenshots/phone-as-webcam.png" alt="ใช้มือถือ Android เป็นเว็บแคมบนคอมสำหรับ OBS, Zoom และ Google Meet"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/settings-low-latency.png" alt="การตั้งค่าสตรีมของ Phoneport: พรีเซ็ต low latency, balanced และ quality, codec H.264, H.265 และ AV1, bitrate และเฟรมเรต"></td>
<td width="50%" valign="top">

### ใช้พรีเซ็ตแทนการพิมพ์ flag
เลือก **Low latency**, **Balanced** หรือ **Quality** หรือจะตั้ง codec (H.264, H.265, AV1), bitrate, เฟรมเรต และแหล่งเสียงเองก็ได้ แต่ละเครื่องเก็บการตั้งค่าแยกกัน ตัวเลือกอื่น ๆ: ปิดหน้าจอมือถือระหว่าง mirror, ไม่ให้เครื่องหลับ (stay awake), ซิงก์คลิปบอร์ด, อยู่บนสุดเสมอ (always on top) และเต็มจอ

</td>
</tr>
</table>

<a id="screenshots"></a>
## ภาพหน้าจอ

<table>
<tr>
<td><img src="assets/screenshots/android-screen-mirroring-pc.png" alt="Mirror หน้าจอ Android บนคอม"></td>
<td><img src="assets/screenshots/multi-device-mirroring.png" alt="Mirror หน้าจอ Android หลายเครื่อง"></td>
<td><img src="assets/screenshots/wireless-pairing-qr.png" alt="จับคู่ไร้สายด้วย QR code"></td>
</tr>
<tr>
<td align="center"><sub><b>Mirror</b>: ควบคุมด้วยเมาส์และคีย์บอร์ด</sub></td>
<td align="center"><sub><b>Devices</b>: พิมพ์ลงทุกเครื่องพร้อมกัน</sub></td>
<td align="center"><sub><b>Pair</b>: QR code ผ่าน Wi-Fi</sub></td>
</tr>
<tr>
<td><img src="assets/screenshots/game-keymapping-keyboard-mouse.png" alt="แมปปุ่มเกมด้วยคีย์บอร์ดและเมาส์"></td>
<td><img src="assets/screenshots/phone-as-webcam.png" alt="ใช้มือถือเป็นเว็บแคม"></td>
<td><img src="assets/screenshots/settings-low-latency.png" alt="การตั้งค่าสตรีมแบบความหน่วงต่ำ"></td>
</tr>
<tr>
<td align="center"><sub><b>Keymap</b>: เล่นเกมมือถือบนคอม</sub></td>
<td align="center"><sub><b>Camera</b>: ใช้มือถือเป็นเว็บแคม</sub></td>
<td align="center"><sub><b>Settings</b>: พรีเซ็ตและ codec</sub></td>
</tr>
</table>

<a id="download--install"></a>
## ดาวน์โหลดและติดตั้ง

| ระบบปฏิบัติการ | แพ็กเกจ | คำสั่ง / ลิงก์ |
|---|---|---|
| **Windows 10 / 11** (x64, ARM64) | ตัวติดตั้ง `.exe` · แบบพกพา (portable) `.zip` | [Phoneport-Setup-1.0.0-x64.exe](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest) |
| | winget | `winget install Phoneport.Phoneport` |
| | Scoop | `scoop bucket add extras && scoop install phoneport` |
| **macOS 12+** (Apple Silicon และ Intel) | Universal `.dmg` | [Phoneport-1.0.0-universal.dmg](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest) |
| | Homebrew | `brew install --cask phoneport` |
| **Linux** (x86_64, arm64) | AppImage · `.deb` · Flatpak | [Phoneport-1.0.0-x86_64.AppImage](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest) · `flatpak install flathub app.phoneport.Phoneport` |

มี `adb` (platform-tools 35) และ scrcpy server มาให้ในตัว ถ้าคุณมี `adb` อยู่ใน `PATH` อยู่แล้ว จะให้ Phoneport ใช้ตัวนั้นแทนก็ได้ (*Settings → About*)

**ความต้องการของระบบ**

| | ขั้นต่ำ | หมายเหตุ |
|---|---|---|
| มือถือ | Android 5.0 (API 21) | เปิด USB debugging ไว้ ไม่ต้อง root |
| ส่งเสียงมาที่คอม | Android 11 | เลือกแหล่งเสียงได้ทั้งเสียงที่มือถือเล่น (playback) หรือไมโครโฟน |
| จับคู่ไร้สายด้วย QR | Android 11 | Android 5–10: ต่อผ่าน USB หนึ่งครั้งก่อน แล้วค่อยสลับไปใช้ Wi-Fi |
| ใช้กล้องเป็นเว็บแคม | Android 12 | |
| Virtual display | Android 10 | |
| คอมพิวเตอร์ | Windows 10, macOS 12, Ubuntu 22.04 หรือใกล้เคียง | GPU ตัวไหนก็ได้ที่ถอดรหัส H.264 ได้ ส่วน H.265 / AV1 ต้องมีฮาร์ดแวร์รองรับจึงจะได้ความหน่วงต่ำที่สุด |

> ทุก release มีลายเซ็นดิจิทัลและแนบ checksum แบบ SHA-256 มาให้ ดาวน์โหลดจาก [GitHub Releases](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases) เท่านั้น

<a id="quick-start-2-minutes"></a>
## เริ่มใช้งานใน 2 นาที

1. **เปิด USB debugging** บนมือถือ: *Settings → About phone* → แตะ *Build number* 7 ครั้ง → *Settings → System → Developer options* → *USB debugging* (ถ้าเครื่องเป็นเมนูภาษาไทย: *การตั้งค่า → เกี่ยวกับโทรศัพท์* → *หมายเลขบิลด์* → *ระบบ → ตัวเลือกสำหรับนักพัฒนาแอป* → *การแก้ไขข้อบกพร่อง USB* โดยชื่อเมนูอาจต่างกันเล็กน้อยตามยี่ห้อ)
2. **เสียบสายต่อมือถือเข้ากับคอม** แล้วแตะ *Allow* (อนุญาต) ในหน้าต่างถาม "Allow USB debugging?" (ติ๊ก *Always allow from this computer* ไว้ด้วย)
3. **เปิด Phoneport** มือถือจะขึ้นมาในแถบอุปกรณ์ แล้วหน้าจอก็เริ่ม mirror ทันที คลิกเมาส์แทนการแตะ และพิมพ์จากคีย์บอร์ดได้เลย

<details>
<summary><b>เชื่อมต่อผ่าน Wi-Fi แทน</b></summary>

1. มือถือและคอมอยู่ในเครือข่ายเดียวกัน และใช้ Android 11 ขึ้นไป
2. Phoneport → *Pair* → *QR code*
3. บนมือถือ: *Developer options → Wireless debugging → Pair device with QR code* แล้วสแกนโค้ด เท่านี้ก็เสร็จ ครั้งต่อไปมือถือจะเชื่อมต่อใหม่เอง

สำหรับ Android 10 ลงไป ให้ต่อผ่าน USB หนึ่งครั้งก่อน แล้วเลือก *Switch to Wi-Fi* ในเมนูของอุปกรณ์
</details>

<details>
<summary><b>คอมมองไม่เห็นมือถือ</b></summary>

- ใช้สายที่รับส่งข้อมูลได้ ไม่ใช่สายชาร์จอย่างเดียว และลองเปลี่ยนช่อง USB ดู
- ปลดล็อกมือถือ แล้วดูว่ามีหน้าต่าง "Allow USB debugging?" ขึ้นมาหรือไม่
- Windows: ถ้าใน Device Manager ขึ้นว่าเป็นอุปกรณ์ *Unknown* ให้ติดตั้ง USB driver ของยี่ห้อมือถือคุณ
- ดูหมายเหตุสำหรับ Samsung และ Xiaomi ได้ใน[คำถามที่พบบ่อย](#faq)
</details>

<a id="phoneport-vs-scrcpy-vysor-airdroid-cast-apowermirror-phone-link-qtscrcpy"></a>
## Phoneport เทียบกับ scrcpy, Vysor, AirDroid Cast, ApowerMirror, Phone Link, QtScrcpy

| | **Phoneport** | scrcpy | Vysor | AirDroid Cast | ApowerMirror | Phone Link | QtScrcpy |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| ราคา | **ฟรี (MIT)** | ฟรี | Freemium | Freemium | Freemium | ฟรี | ฟรี |
| เป็นแอปแบบกราฟิก (GUI) | ✓ | command line | ✓ | ✓ | ✓ | ✓ | ✓ |
| ไม่ต้องลงอะไรในมือถือ | ✓ | ✓ | — | — | — | — | ✓ |
| 1080p+ และเฟรมเรตสูงแบบฟรี | ✓ | ✓ | เสียเงิน | เสียเงิน | เสียเงิน | — | ✓ |
| ส่งเสียงมาที่คอม | ✓ | ✓ | เสียเงิน | ✓ | ✓ | บางส่วน | — |
| จับคู่ไร้สายด้วย QR code | ✓ | ตั้งค่าเอง | เสียเงิน | ✓ | ✓ | ✓ | ตั้งค่าเอง |
| ต่อหลายเครื่องพร้อมกัน | ✓ | ✓ | ✓ | เสียเงิน | บางส่วน | — | ✓ |
| แมปปุ่มสำหรับเล่นเกม | ✓ | — | — | — | บางส่วน | — | ✓ |
| ลาก APK มาวางเพื่อติดตั้ง | ✓ | ✓ | ✓ | — | — | — | ✓ |
| อัดหน้าจอ | ✓ | ✓ | — | ✓ | ✓ | — | ✓ |
| ใช้มือถือเป็นเว็บแคม | ✓ | เฉพาะ Linux | — | — | — | Windows 11 | — |
| โอเพนซอร์ส | ✓ | ✓ | — | — | — | — | ✓ |
| Windows, macOS และ Linux | ✓ | ✓ | ✓ | Win, Mac | Win, Mac | Windows | ✓ |

**กำลังหาโปรแกรมฟรีมาใช้แทน Vysor อยู่ใช่ไหม?** Phoneport เป็นทางเลือกฟรีแบบโอเพนซอร์สแทน Vysor, AirDroid Cast, ApowerMirror และ Phone Link และเป็น GUI ให้ scrcpy ที่เร็วเท่ากัน

<sub>ตารางเปรียบเทียบอ้างอิงจากข้อมูลที่เปิดเผยต่อสาธารณะ ณ ตอนที่ออก v1.0.0 เครื่องหมายการค้าเป็นของเจ้าของแต่ละราย เจอข้อมูลผิด? [เปิด issue](https://github.com/manemaidinferno/phoneport-scrcpy-gui/issues) แจ้งได้เลย</sub>

<a id="use-cases"></a>
## ตัวอย่างการใช้งาน

### Mirror หน้าจอมือถือขึ้นโน้ตบุ๊กโดยไม่ต้องลงแอป
Phoneport คุยกับมือถือผ่าน `adb` ซึ่งเป็นช่องทางเดียวกับที่ Android Studio ใช้ ไม่มีการติดตั้งอะไรจาก Play Store และไม่มีอะไรค้างทำงานอยู่หลังตัดการเชื่อมต่อ เพราะ scrcpy server ถูกคัดลอกไปไว้ในโฟลเดอร์ชั่วคราว และถูกลบออกเมื่อจบ session

### Mirror หน้าจอ Android โดยไม่ต้อง root
ทั้งการ mirror หน้าจอ การควบคุม เสียง การอัดหน้าจอ และการส่งไฟล์ ใช้ได้ครบบนมือถือเดิม ๆ ที่ไม่ได้ดัดแปลงอะไร แค่เปิด USB debugging ไว้ ไม่มีกรณีไหนที่ต้อง root

### เล่นเกมมือถือบนคอมด้วยคีย์บอร์ดและเมาส์
ตั้ง key map ครั้งเดียวต่อเกม แล้วเล่นบนจอคอมที่ใหญ่กว่า พร้อม input lag ที่ต่ำกว่าการ cast หน้าจอ ส่วนจอยเกมจริงก็ต่อใช้ผ่านไปยังมือถือได้บน Android 11 ขึ้นไป

### ใช้มือถือเป็นเว็บแคม
กล้องมือถือรุ่นใหม่ ๆ ภาพดีกว่าเว็บแคมโน้ตบุ๊กแทบทุกตัว เลือก *Phoneport Camera* ใน OBS, Zoom, Google Meet, Teams หรือ Discord แล้วสลับเลนส์ได้จากในแอป

### Mirror หน้าจอ Android แบบไร้สาย
จับคู่ด้วย QR code ครั้งเดียว แล้วมือถือจะเชื่อมต่อผ่าน Wi-Fi ให้เองทุกครั้งที่ทั้งสองเครื่องอยู่ในเครือข่ายเดียวกัน โดย Wi-Fi 5 GHz ให้ความหน่วงราว 40–60 ms

### สำหรับนักพัฒนาและ QA tester
Mirror มือถือทดสอบ 4 เครื่องพร้อมกัน พิมพ์ข้อความเดียวกันลงทุกเครื่อง ติดตั้ง APK ตัวใหม่ด้วยการลากมาวางบนหน้าต่าง แล้วอัดคลิปบั๊กพร้อมเสียงได้เลย Phoneport แสดง serial, เวอร์ชัน Android และการเชื่อมต่อของแต่ละเครื่อง

### พรีเซนต์ เดโม และงานซัพพอร์ต
โชว์แอปบนโปรเจกเตอร์หรือในวิดีโอคอล โดยปิดหน้าจอมือถือไว้เพื่อประหยัดแบตเตอรี่ และไม่ให้การแจ้งเตือนไปโผล่บนตัวเครื่อง

<a id="faq"></a>
## คำถามที่พบบ่อย (FAQ)

<details>
<summary><b>Phoneport ปลอดภัยไหม?</b></summary>

ปลอดภัย Phoneport ทำงานบนคอมของคุณ และคุยกับมือถือผ่าน debugging bridge ของ Android เอง (`adb`) ไม่มีการอัปโหลดอะไร ไม่ต้องมีบัญชี และไม่มี telemetry การเชื่อมต่อไร้สายใช้ wireless debugging ของ Android ซึ่งเข้ารหัสไว้ โค้ดเป็นโอเพนซอร์ส และทุก release มีลายเซ็นดิจิทัล
</details>

<details>
<summary><b>ต้อง root ไหม?</b></summary>

ไม่ต้อง ทุกฟีเจอร์ใช้ได้บนมือถือปกติที่ไม่ได้ root สิ่งที่ต้องทำมีแค่เปิด USB debugging ใน Developer options
</details>

<details>
<summary><b>ต้องลงแอปในมือถือไหม?</b></summary>

ไม่ต้อง ตอนเชื่อมต่อ Phoneport จะส่ง server ตัวเล็ก ๆ (scrcpy server) ไปไว้ในโฟลเดอร์ชั่วคราวผ่าน `adb` แล้วลบออกให้เมื่อเลิกใช้ จะไม่มีอะไรไปโผล่ในรายการแอปของคุณ
</details>

<details>
<summary><b>หน่วงแค่ไหน?</b></summary>

ประมาณ 30–40 ms ผ่าน USB เมื่อใช้พรีเซ็ต Low latency และ 40–60 ms ผ่าน Wi-Fi 5 GHz แถบสถิติใต้หน้าจอ mirror จะแสดงตัวเลขจริงแบบสด ๆ ถ้าลดความละเอียด ใช้ H.264 และเสียบช่อง USB 3 จะได้ความหน่วงต่ำที่สุด
</details>

<details>
<summary><b>Wi-Fi หรือ USB ควรใช้แบบไหน?</b></summary>

ใช้ USB ถ้าต้องการความหน่วงต่ำสุดและ bitrate สูงสุด แถมชาร์จมือถือไปด้วย ใช้ Wi-Fi ถ้าอยากขยับตัวได้อิสระ โดยควรใช้คลื่น 5 GHz และอยู่ใกล้เราเตอร์ จะใช้ผสมกันก็ได้ เช่น เครื่องหนึ่งต่อ USB อีกเครื่องต่อ Wi-Fi
</details>

<details>
<summary><b>ส่งเสียงมาที่คอมได้ไหม?</b></summary>

ได้ บน Android 11 ขึ้นไป เลือก *Playback* เพื่อฟังเสียงที่มือถือกำลังเล่น หรือ *Microphone* เพื่อรับเสียงจากไมค์ของมือถือ ส่วน Android 10 ลงไป ภาพใช้ได้ตามปกติ แต่เสียงจะยังออกที่มือถือ
</details>

<details>
<summary><b>เปิด USB debugging ยังไง?</b></summary>

ไปที่ *Settings → About phone* → แตะ *Build number* 7 ครั้งจนขึ้นข้อความ "You are now a developer" จากนั้นไปที่ *Settings → System → Developer options* → เปิด *USB debugging* เมื่อเสียบสายแล้ว ให้แตะ *Allow* บนมือถือ (ในเมนูภาษาไทยคือ *เกี่ยวกับโทรศัพท์* → *หมายเลขบิลด์* → *ตัวเลือกสำหรับนักพัฒนาแอป* → *การแก้ไขข้อบกพร่อง USB* → *อนุญาต* โดยชื่อเมนูอาจต่างกันเล็กน้อยตามยี่ห้อ)
</details>

<details>
<summary><b>Samsung: USB debugging เป็นสีเทากดไม่ได้ หรือคอมมองไม่เห็นมือถือ</b></summary>

บน One UI 6 ขึ้นไป ให้ปิด *Settings → Security and privacy → Auto Blocker* เพราะฟีเจอร์นี้บล็อกคำสั่งผ่าน USB ถ้ามือถือชาร์จไฟอย่างเดียว ให้ดึงแถบแจ้งเตือนลงมา แล้วตั้ง USB เป็น *Transferring files* (ถ่ายโอนไฟล์) ส่วนบน Windows ให้ติดตั้ง USB driver ของ Samsung
</details>

<details>
<summary><b>Xiaomi, Redmi, POCO: mirror หน้าจอได้ แต่คลิกหรือพิมพ์แล้วไม่มีอะไรเกิดขึ้น</b></summary>

ใน *Developer options* ให้เปิด *USB debugging (Security settings)* เพิ่มด้วย โดย MIUI และ HyperOS อาจให้ล็อกอิน Mi account และใส่ซิมการ์ดก่อนจึงจะเปิดได้ ส่วน OPPO, realme และ OnePlus (ColorOS) ให้เปิด *Disable permission monitoring* ใน Developer options
</details>

<details>
<summary><b>เล่นเกมด้วยคีย์บอร์ดและเมาส์ได้ไหม? จะโดนแบนหรือเปล่า?</b></summary>

เล่นได้ ผ่านหน้า Keymap โดย Phoneport ส่ง touch event ธรรมดาแบบเดียวกับการใช้นิ้วแตะ และไม่ได้ดัดแปลงตัวเกม แต่เกมแข่งขันบางเกมมีข้อกำหนดห้ามใช้การแมป input ทุกรูปแบบ จึงควรตรวจสอบกฎของเกมที่คุณเล่นก่อน
</details>

<details>
<summary><b>ใช้มือถือเป็นเว็บแคมได้ไหม?</b></summary>

ได้ บน Android 12 ขึ้นไป เปิด *Camera → Webcam* แล้วเลือก *Phoneport Camera* ในแอปวิดีโอที่คุณใช้ ใช้ได้กับ OBS, Zoom, Google Meet, Teams และ Discord บน Windows และ macOS และใช้ผ่าน v4l2loopback บน Linux
</details>

<details>
<summary><b>Phoneport ใช้แทน Vysor แบบฟรีได้ไหม?</b></summary>

ได้ Phoneport มีฟีเจอร์หลักของ Vysor ครบ (mirror หน้าจอ, ควบคุม, ไร้สาย, ลากไฟล์มาวาง) พร้อมความละเอียดเต็ม เฟรมเรตสูง และเสียง ให้ใช้ฟรี โดยไม่ต้องลงแอปในมือถือ
</details>

<a id="roadmap"></a>
## โรดแมป

- [x] Mirror หน้าจอและควบคุมแบบความหน่วงต่ำ (เอนจิน scrcpy 3.1)
- [x] จับคู่ไร้สายด้วย QR code และรหัสจับคู่
- [x] หน้ารวมหลายเครื่อง (multi-device wall) พร้อม Type on all
- [x] โปรไฟล์แมปปุ่มสำหรับเกม
- [x] ใช้กล้องเป็นเว็บแคม และ virtual display
- [ ] ตัวแก้ไขการแมปปุ่มจอยเกม
- [ ] โปรไฟล์ key map ที่แชร์กันได้สำหรับเกมยอดนิยม
- [ ] ระบบอัตโนมัติ: บันทึก input แล้วเล่นซ้ำบนหลายเครื่อง
- [ ] ตัวเรียกดูไฟล์ในที่เก็บข้อมูลของมือถือ
- [ ] เข้าถึงมือถือที่อยู่คนละเครือข่ายจากระยะไกล

ร่วมโหวตฟีเจอร์ได้ที่ [Discussions](https://github.com/manemaidinferno/phoneport-scrcpy-gui/discussions)

<a id="built-with"></a>
## เทคโนโลยีที่ใช้

<p>
<img src="https://img.shields.io/badge/scrcpy-3.1%20server-243052?style=flat-square&labelColor=121a2e&logo=android&logoColor=eef1f8" alt="scrcpy server">
<img src="https://img.shields.io/badge/Rust-core-243052?style=flat-square&labelColor=121a2e&logo=rust&logoColor=eef1f8" alt="Rust">
<img src="https://img.shields.io/badge/Tauri-2-243052?style=flat-square&labelColor=121a2e&logo=tauri&logoColor=eef1f8" alt="Tauri">
<img src="https://img.shields.io/badge/React-UI-243052?style=flat-square&labelColor=121a2e&logo=react&logoColor=eef1f8" alt="React">
<img src="https://img.shields.io/badge/FFmpeg-decoding-243052?style=flat-square&labelColor=121a2e&logo=ffmpeg&logoColor=eef1f8" alt="FFmpeg">
<img src="https://img.shields.io/badge/adb-platform--tools%2035-243052?style=flat-square&labelColor=121a2e&logo=android&logoColor=eef1f8" alt="Android platform-tools">
</p>

ไฟล์ต้นฉบับงานออกแบบ UI อยู่ใน [``](design notes) ภาพหน้าจอและ GIF ทุกภาพใน README นี้เรนเดอร์มาจากที่นั่น

<a id="contributing"></a>
## ร่วมพัฒนา

ยินดีรับทั้งการรายงานบั๊ก, โปรไฟล์ key map, งานแปลภาษา และโค้ด อ่าน [CONTRIBUTING.md](CONTRIBUTING.md) เลือก [`good first issue`](https://github.com/manemaidinferno/phoneport-scrcpy-gui/labels/good%20first%20issue) สักข้อ แล้วมาคุยกันใน [Discord](https://github.com/DISCORD_INVITE)

<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/graphs/contributors"><img src="https://contrib.rocks/image?repo=manemaidinferno/phoneport-scrcpy-gui" alt="ผู้ร่วมพัฒนา Phoneport"></a>

### ประวัติยอด Star

<a href="https://star-history.com/#manemaidinferno/phoneport-scrcpy-gui&Date">
  <img src="https://api.star-history.com/svg?repos=manemaidinferno/phoneport-scrcpy-gui&type=Date&theme=dark" alt="กราฟประวัติยอด Star ของ Phoneport" width="600">
</a>

<a id="license--credits"></a>
## สัญญาอนุญาตและเครดิต

Phoneport เผยแพร่ภายใต้[สัญญาอนุญาต MIT](LICENSE)

Phoneport สร้างบน [scrcpy](https://github.com/Genymobile/scrcpy) ของ Genymobile และ Romain Vimont ซึ่งเผยแพร่ภายใต้ Apache License 2.0 ไฟล์ binary ของ scrcpy server ที่มาพร้อม Phoneport ไม่ได้ถูกดัดแปลง และมีสัญญาอนุญาตกับ notice ของ scrcpy แนบอยู่ในทุก release (`licenses/scrcpy-LICENSE.txt`) ขอขอบคุณผู้สร้างและผู้ร่วมพัฒนา scrcpy ทุกคน Phoneport เป็นโปรเจกต์อิสระ ไม่มีส่วนเกี่ยวข้องกับ Genymobile และไม่ได้รับการรับรองจาก Genymobile

Android เป็นเครื่องหมายการค้าของ Google LLC ชื่อผลิตภัณฑ์อื่น ๆ เป็นเครื่องหมายการค้าของเจ้าของแต่ละราย

---

<div align="center">

**ถ้า Phoneport มีประโยชน์กับคุณ ฝากกด Star ให้ repo นี้ด้วย จะช่วยให้คนอื่นหา scrcpy GUI ฟรีเจอได้ง่ายขึ้น**

<sub>คำค้นหา: scrcpy GUI · mirror หน้าจอ Android ขึ้นคอม · สะท้อนหน้าจอมือถือขึ้นคอม · ควบคุมมือถือ Android ผ่านคอม · mirror หน้าจอ Android ขึ้น Windows · โปรแกรมฟรีใช้แทน Vysor · ต่อมือถือขึ้นจอโน้ตบุ๊กโดยไม่ต้องลงแอป · mirror หน้าจอ Android ไม่ต้อง root · mirror หน้าจอ Android แบบไร้สาย · เล่นเกมมือถือบนคอมด้วยคีย์บอร์ด · ใช้มือถือเป็นเว็บแคม</sub>

</div>
