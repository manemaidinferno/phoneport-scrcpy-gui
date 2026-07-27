<p align="center"><a href="README.md">English</a> · <a href="README.es.md">Español</a> · <b>العربية</b> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a></p>

<div dir="rtl">

<div align="center">

<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Phoneport — واجهة رسومية مجانية لـ scrcpy لعرض شاشة أندرويد والتحكم فيه على Windows وmacOS وLinux">
</a>

<h1>Phoneport — واجهة scrcpy رسومية مجانية لعرض شاشة أندرويد على Windows وmacOS وLinux</h1>

<p>
<b>اعرض شاشة أندرويد على الكمبيوتر</b> و<b>تحكّم فيه بلوحة المفاتيح والماوس</b>: زمن استجابة ~35 ms، حتى 120 fps، صوت، تسجيل، اقتران لاسلكي عبر رمز QR وتثبيت ملفات APK بالسحب والإفلات.<br>
مبني على محرك scrcpy مفتوح المصدر. بدون روت، بدون تثبيت أي شيء على الهاتف، بدون حساب، بدون إعلانات.
</p>

<p>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest"><img src="https://img.shields.io/github/v/release/manemaidinferno/phoneport-scrcpy-gui?style=flat-square&labelColor=121a2e&color=4f7dff&label=release" alt="أحدث إصدار من Phoneport"></a>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/stargazers"><img src="https://img.shields.io/github/stars/manemaidinferno/phoneport-scrcpy-gui?style=flat-square&labelColor=121a2e&color=243052" alt="نجوم GitHub"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-243052?style=flat-square&labelColor=121a2e" alt="رخصة MIT"></a>
<img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-243052?style=flat-square&labelColor=121a2e" alt="Windows وmacOS وLinux">
<img src="https://img.shields.io/badge/Android-5.0%2B-243052?style=flat-square&labelColor=121a2e&logo=android&logoColor=eef1f8" alt="أندرويد 5.0 وأحدث">
<a href="https://github.com/DISCORD_INVITE"><img src="https://img.shields.io/discord/?style=flat-square&labelColor=121a2e&color=243052&label=discord&logo=discord&logoColor=eef1f8" alt="انضم إلى خادم Phoneport على Discord"></a>
</p>

<p>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest/download/phoneport-scrcpy-gui.zip"><img src="https://img.shields.io/badge/Download%20for-Windows-4f7dff?style=for-the-badge&labelColor=121a2e&logo=windows&logoColor=white" alt="تنزيل Phoneport لعرض شاشة أندرويد على Windows" height="38"></a>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest/download/phoneport-scrcpy-gui.zip"><img src="https://img.shields.io/badge/Download%20for-macOS-1a2440?style=for-the-badge&labelColor=121a2e&logo=apple&logoColor=white" alt="تنزيل Phoneport لعرض شاشة أندرويد على macOS" height="38"></a>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest/download/phoneport-scrcpy-gui.zip"><img src="https://img.shields.io/badge/Download%20for-Linux-1a2440?style=for-the-badge&labelColor=121a2e&logo=linux&logoColor=white" alt="تنزيل Phoneport لعرض شاشة أندرويد على Linux" height="38"></a>
</p>

<p>
<a href="#features">الميزات</a> ·
<a href="#download--install">التثبيت</a> ·
<a href="#phoneport-vs-scrcpy-vysor-airdroid-cast-apowermirror-phone-link-qtscrcpy">المقارنة</a> ·
<a href="#faq">الأسئلة الشائعة</a>
</p>

<img src="assets/gifs/wireless-qr-connect.gif" width="92%" alt="عرض توضيحي لـ Phoneport: اقتران هاتف أندرويد عبر Wi-Fi بمسح رمز QR، ثم تظهر شاشة الهاتف على الكمبيوتر">

</div>

Phoneport واجهة رسومية مجانية ومفتوحة المصدر لـ scrcpy على Windows وmacOS وLinux، تعرض شاشة هاتف أندرويد على الكمبيوتر وتتيح لك التحكم فيه بلوحة المفاتيح والماوس.

<a id="at-a-glance"></a>
## نظرة سريعة

| | **Phoneport** |
|---|---|
| ما هو | تطبيق سطح مكتب (واجهة رسومية لـ scrcpy) لعرض شاشة أندرويد والتحكم فيه من الكمبيوتر |
| السعر | مجاني: بلا علامة مائية، بلا حد زمني، بلا باقة مدفوعة |
| الرخصة | MIT · يتضمن خادم scrcpy دون أي تعديل (Apache-2.0) |
| الأنظمة | Windows 10 / 11 (x64، ARM64) · macOS 12+ · Linux (x86_64، arm64) · الهاتف: أندرويد 5.0+ |
| يعمل دون إنترنت / البيانات | نعم. يعمل على جهازك عبر `adb`؛ لا يُرفع أي شيء، بلا حساب، بلا قياس عن بُعد (telemetry) |
| جهة الهاتف | بلا روت ولا تطبيق للتثبيت: يُنسخ خادم scrcpy إلى مجلد مؤقت ويُحذف عند انتهاء الجلسة |
| الميزات الرئيسية | عرض بزمن ~35 ms حتى 120 fps · صوت · اقتران لاسلكي عبر QR · تثبيت APK بالسحب والإفلات · تسجيل · تعيين مفاتيح الألعاب · الهاتف ككاميرا ويب · عدة أجهزة في آن واحد |
| بديل لـ | Vysor وAirDroid Cast وApowerMirror وPhone Link؛ وواجهة رسومية لـ scrcpy |
| الإصدار | 1.0.0 (محرك scrcpy 3.1) |

---

<a id="table-of-contents"></a>
## المحتويات

- [لماذا Phoneport؟](#why-phoneport)
- [الميزات](#features)
- [لقطات الشاشة](#screenshots)
- [التنزيل والتثبيت](#download--install)
- [البدء السريع (دقيقتان)](#quick-start-2-minutes)
- [Phoneport مقارنةً بـ scrcpy وVysor وAirDroid Cast وApowerMirror وPhone Link وQtScrcpy](#phoneport-vs-scrcpy-vysor-airdroid-cast-apowermirror-phone-link-qtscrcpy)
- [حالات الاستخدام](#use-cases)
- [الأسئلة الشائعة](#faq)
- [خارطة الطريق](#roadmap)
- [التقنيات المستخدمة](#built-with)
- [المساهمة](#contributing)
- [الرخصة والشكر](#license--credits)

<a id="why-phoneport"></a>
## لماذا Phoneport؟

scrcpy هو أسرع طريقة لعرض شاشة أندرويد على الكمبيوتر، لكنه أداة سطر أوامر. أما البدائل السهلة فتُثبّت تطبيقًا على هاتفك، أو تحصر النسخة المجانية في دقة منخفضة، أو تطلب حسابًا. **Phoneport يضع محرك scrcpy داخل تطبيق سطح مكتب حقيقي.**

- **سريع.** نفس مسار المعالجة منخفض التأخير الذي يستخدمه scrcpy: نحو 35 ms عبر USB، ودقة 1080p حتى 120 fps، وفك ترميز بالعتاد.
- **لا شيء على الهاتف.** بلا تطبيق، بلا روت، بلا حساب. الشيء الوحيد الذي تفعّله هو تصحيح أخطاء USB.
- **كل شيء بنقرة.** اقتران لاسلكي عبر رمز QR، وسحب الملفات وإفلاتها، وتسجيل، وتعيين مفاتيح، وإعدادات جاهزة بدلًا من خيارات سطر الأوامر.
- **مجاني ومفتوح المصدر (MIT).** بلا علامة مائية، بلا حد زمني، بلا باقة مدفوعة. يعمل دون إنترنت.

<a id="features"></a>
## الميزات

<table>
<tr>
<td width="50%" valign="top">

### عرض منخفض التأخير وتحكم كامل
شاهد هاتفك على الكمبيوتر في الوقت الفعلي واستخدمه **بالماوس ولوحة المفاتيح**: انقر للمس، ومرّر، واسحب، واكتب بلوحة مفاتيح حقيقية، وانسخ والصق في الاتجاهين. يوفّر شريط تحكم عائم أزرار الرئيسية والرجوع والتطبيقات الأخيرة ومستوى الصوت والتدوير ولقطة الشاشة، ولكلٍّ منها اختصار (<kbd>Alt</kbd> + <kbd>H</kbd>، <kbd>Alt</kbd> + <kbd>B</kbd> وهكذا). **يُنقل الصوت** من الهاتف على أندرويد 11 وأحدث.

</td>
<td width="50%"><img src="assets/screenshots/android-screen-mirroring-pc.png" alt="Phoneport يعرض شاشة هاتف أندرويد على كمبيوتر Windows مع شريط تحكم وبطاقة لإفلات الملفات وإحصاءات 120 fps و34 ms"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/wireless-pairing-qr.png" alt="عرض شاشة أندرويد لاسلكيًا: اقتران الهاتف عبر Wi-Fi برمز QR أو برمز اقتران من ستة أرقام"></td>
<td width="50%" valign="top">

### اقتران لاسلكي عبر رمز QR
وداعًا لأمر `adb pair` وأرقام المنافذ. افتح *تصحيح الأخطاء اللاسلكي* على الهاتف، وامسح رمز QR الظاهر على الشاشة، فيتصل Phoneport ويتذكر الجهاز. وإن لم تكن الكاميرا في متناولك، يتوفر رمز اقتران من ستة أرقام وقائمة بالهواتف المكتشفة على شبكتك. يعمل مع أندرويد 11 وأحدث.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### اسحب الملفات وأفلتها، وثبّت ملفات APK
أفلت ملف **APK** على نافذة العرض لتثبيته، أو أفلت أي ملف آخر لنسخه إلى `Download`. يظهر التقدم على شاشة الهاتف نفسها، ويمكن وضع عدة ملفات في قائمة الانتظار. مفيد لاختبار الإصدارات وتثبيت التطبيقات يدويًا دون عناء توصيل الكابل وفصله.

</td>
<td width="50%"><img src="assets/gifs/drag-drop-apk-install.gif" alt="اسحب ملف APK من الكمبيوتر إلى شاشة هاتف أندرويد المعروضة فيُثبَّت مع حلقة تقدم"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/game-keymap-overlay.gif" alt="العب ألعاب الجوال على الكمبيوتر بلوحة المفاتيح والماوس: WASD والمسافة والتصويب بالماوس معيّنة على أزرار اللمس في الشاشة"></td>
<td width="50%" valign="top">

### لوحة المفاتيح والماوس لألعاب الجوال
عيّن المفاتيح على عناصر التحكم في الشاشة: **WASD** لعصا التحكم، و**المسافة** للقفز، و**الماوس** للتصويب والإطلاق. ضع شارات المفاتيح بسحبها فوق اللعبة، واحفظ ملفًا شخصيًا لكل لعبة، وبدّل بينها بنقرة واحدة. مفتاح <kbd>Alt</kbd> يحرّر الماوس.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### عدة أجهزة في آن واحد
اعرض عدة هواتف جنبًا إلى جنب، لكلٍّ منها إعداد جودة خاص واتصال خاص (USB أو Wi-Fi). ميزة **الكتابة على الكل** (Type on all) ترسل النص والمفاتيح نفسها إلى جميع الأجهزة دفعة واحدة، وهي مفيدة لضمان الجودة واختبار التطبيقات وإعداد مجموعة من الهواتف.

</td>
<td width="50%"><img src="assets/screenshots/multi-device-mirroring.png" alt="اعرض عدة هواتف أندرويد في الوقت نفسه على كمبيوتر واحد واكتب عليها جميعًا في آن واحد"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/screen-recording.gif" alt="سجّل شاشة أندرويد مع الصوت من الكمبيوتر واحفظها كملف MP4"></td>
<td width="50%" valign="top">

### تسجيل الشاشة ولقطات الشاشة
سجّل شاشة الهاتف **مع الصوت** بصيغة MP4 أو MKV بنقرة واحدة (<kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd>)، دون تطبيق تسجيل ودون مؤشر التسجيل في شريط حالة الهاتف. تُحفظ لقطات الشاشة بالدقة الكاملة.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### استخدم هاتفك ككاميرا ويب أو كشاشة ثانية
حوّل كاميرا الهاتف إلى **Phoneport Camera**، وهي كاميرا ويب افتراضية لـ OBS وZoom وGoogle Meet وTeams وDiscord (أندرويد 12 وأحدث). أو افتح **شاشة افتراضية** على الهاتف وشغّل التطبيقات فيها بينما تبقى شاشة الهاتف الأصلية متاحة.

</td>
<td width="50%"><img src="assets/screenshots/phone-as-webcam.png" alt="استخدم هاتف أندرويد ككاميرا ويب على الكمبيوتر لـ OBS وZoom وGoogle Meet"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/settings-low-latency.png" alt="إعدادات البث في Phoneport: إعدادات جاهزة للتأخير المنخفض والتوازن والجودة، وترميزات H.264 وH.265 وAV1، ومعدل البت ومعدل الإطارات"></td>
<td width="50%" valign="top">

### إعدادات جاهزة بدلًا من خيارات الأوامر
اختر **تأخير منخفض** (Low latency) أو **متوازن** (Balanced) أو **جودة** (Quality)، أو اضبط بنفسك الترميز (H.264، H.265، AV1) ومعدل البت ومعدل الإطارات ومصدر الصوت. يحتفظ كل جهاز بإعداداته الخاصة. خيارات أخرى: إطفاء شاشة الهاتف أثناء العرض، وإبقاء الهاتف مستيقظًا، ومزامنة الحافظة، والبقاء فوق النوافذ الأخرى، وملء الشاشة.

</td>
</tr>
</table>

<a id="screenshots"></a>
## لقطات الشاشة

<table>
<tr>
<td><img src="assets/screenshots/android-screen-mirroring-pc.png" alt="عرض شاشة أندرويد على الكمبيوتر"></td>
<td><img src="assets/screenshots/multi-device-mirroring.png" alt="عرض عدة أجهزة أندرويد"></td>
<td><img src="assets/screenshots/wireless-pairing-qr.png" alt="اقتران لاسلكي برمز QR"></td>
</tr>
<tr>
<td align="center"><sub><b>العرض</b>: تحكم بالماوس ولوحة المفاتيح</sub></td>
<td align="center"><sub><b>الأجهزة</b>: الكتابة على الكل</sub></td>
<td align="center"><sub><b>الاقتران</b>: رمز QR عبر Wi-Fi</sub></td>
</tr>
<tr>
<td><img src="assets/screenshots/game-keymapping-keyboard-mouse.png" alt="تعيين مفاتيح الألعاب بلوحة المفاتيح والماوس"></td>
<td><img src="assets/screenshots/phone-as-webcam.png" alt="الهاتف ككاميرا ويب"></td>
<td><img src="assets/screenshots/settings-low-latency.png" alt="إعدادات بث منخفض التأخير"></td>
</tr>
<tr>
<td align="center"><sub><b>تعيين المفاتيح</b>: العب ألعاب الجوال على الكمبيوتر</sub></td>
<td align="center"><sub><b>الكاميرا</b>: الهاتف ككاميرا ويب</sub></td>
<td align="center"><sub><b>الإعدادات</b>: إعدادات جاهزة وترميزات</sub></td>
</tr>
</table>

<a id="download--install"></a>
## التنزيل والتثبيت

| النظام | الحزمة | الأمر / الرابط |
|---|---|---|
| **Windows 10 / 11** (x64، ARM64) | مثبّت `.exe` · نسخة محمولة `.zip` | [Phoneport-Setup-1.0.0-x64.exe](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest) |
| | winget | `winget install Phoneport.Phoneport` |
| | Scoop | `scoop bucket add extras && scoop install phoneport` |
| **macOS 12+** (Apple Silicon وIntel) | `.dmg` عالمي (Universal) | [Phoneport-1.0.0-universal.dmg](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest) |
| | Homebrew | `brew install --cask phoneport` |
| **Linux** (x86_64، arm64) | AppImage · `.deb` · Flatpak | [Phoneport-1.0.0-x86_64.AppImage](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest) · `flatpak install flathub app.phoneport.Phoneport` |

أداة `adb` (platform-tools 35) وخادم scrcpy مضمّنان. إذا كان `adb` موجودًا لديك مسبقًا في `PATH`، يمكن لـ Phoneport استخدامه بدلًا منه (*Settings → About*، أي «الإعدادات ← حول»).

**المتطلبات**

| | الحد الأدنى | ملاحظات |
|---|---|---|
| الهاتف | أندرويد 5.0 (API 21) | تفعيل تصحيح أخطاء USB. بلا روت. |
| نقل الصوت | أندرويد 11 | مصدر التشغيل أو الميكروفون |
| الاقتران اللاسلكي عبر QR | أندرويد 11 | أندرويد 5–10: اتصل مرة واحدة عبر USB، ثم انتقل إلى Wi-Fi |
| الكاميرا ككاميرا ويب | أندرويد 12 | |
| الشاشة الافتراضية | أندرويد 10 | |
| الكمبيوتر | Windows 10 أو macOS 12 أو Ubuntu 22.04 أو ما يماثلها | أي معالج رسوميات يدعم فك ترميز H.264؛ يحتاج H.265 / AV1 إلى دعم عتادي للحصول على أقل تأخير |

> كل إصدار موقّع ويأتي مع مجاميع تحقق SHA-256. نزّل فقط من [GitHub Releases](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases).

<a id="quick-start-2-minutes"></a>
## البدء السريع (دقيقتان)

1. **فعّل تصحيح أخطاء USB** على الهاتف: *الإعدادات ← حول الهاتف* ← اضغط على *رقم الإصدار* سبع مرات ← *الإعدادات ← النظام ← خيارات المطور* ← *تصحيح أخطاء USB* (USB debugging).
2. **وصّل الهاتف بالكابل** واضغط *سماح* في نافذة «هل تريد السماح بتصحيح أخطاء USB؟» (فعّل خيار *السماح دائمًا من هذا الكمبيوتر*).
3. **افتح Phoneport.** يظهر الهاتف في شريط الأجهزة ويبدأ العرض. انقر للمس، واكتب للكتابة.

<details>
<summary><b>الاتصال عبر Wi-Fi بدلًا من ذلك</b></summary>

1. الهاتف والكمبيوتر على الشبكة نفسها؛ أندرويد 11 أو أحدث.
2. Phoneport ← *Pair* (اقتران) ← *QR code* (رمز QR).
3. على الهاتف: *خيارات المطور ← تصحيح الأخطاء اللاسلكي ← إقران الجهاز باستخدام رمز QR*، وامسح الرمز. انتهى؛ في المرة القادمة يعيد الهاتف الاتصال تلقائيًا.

على أندرويد 10 وما قبله، اتصل مرة واحدة عبر USB واختر *Switch to Wi-Fi* (التبديل إلى Wi-Fi) من قائمة الجهاز.
</details>

<details>
<summary><b>الهاتف لا يظهر</b></summary>

- استخدم كابل بيانات، لا كابل شحن فقط، وجرّب منفذ USB آخر.
- افتح قفل الهاتف وابحث عن نافذة «هل تريد السماح بتصحيح أخطاء USB؟».
- على Windows: ثبّت تعريف USB الخاص بالشركة المصنعة لهاتفك إذا ظهر الجهاز كـ *غير معروف* في إدارة الأجهزة.
- راجع ملاحظات Samsung وXiaomi في [الأسئلة الشائعة](#faq).
</details>

<a id="phoneport-vs-scrcpy-vysor-airdroid-cast-apowermirror-phone-link-qtscrcpy"></a>
## Phoneport مقارنةً بـ scrcpy وVysor وAirDroid Cast وApowerMirror وPhone Link وQtScrcpy

| | **Phoneport** | scrcpy | Vysor | AirDroid Cast | ApowerMirror | Phone Link | QtScrcpy |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| السعر | **مجاني (MIT)** | مجاني | مجاني مع ميزات مدفوعة | مجاني مع ميزات مدفوعة | مجاني مع ميزات مدفوعة | مجاني | مجاني |
| تطبيق بواجهة رسومية | ✓ | سطر الأوامر | ✓ | ✓ | ✓ | ✓ | ✓ |
| لا شيء يُثبَّت على الهاتف | ✓ | ✓ | — | — | — | — | ✓ |
| 1080p+ ومعدل إطارات عالٍ مجانًا | ✓ | ✓ | مدفوع | مدفوع | مدفوع | — | ✓ |
| نقل الصوت | ✓ | ✓ | مدفوع | ✓ | ✓ | جزئي | — |
| اقتران لاسلكي عبر رمز QR | ✓ | يدوي | مدفوع | ✓ | ✓ | ✓ | يدوي |
| عدة أجهزة في آن واحد | ✓ | ✓ | ✓ | مدفوع | جزئي | — | ✓ |
| تعيين المفاتيح للألعاب | ✓ | — | — | — | جزئي | — | ✓ |
| تثبيت APK بالسحب والإفلات | ✓ | ✓ | ✓ | — | — | — | ✓ |
| تسجيل الشاشة | ✓ | ✓ | — | ✓ | ✓ | — | ✓ |
| الهاتف ككاميرا ويب | ✓ | Linux فقط | — | — | — | Windows 11 | — |
| مفتوح المصدر | ✓ | ✓ | — | — | — | — | ✓ |
| Windows وmacOS وLinux | ✓ | ✓ | ✓ | Win، Mac | Win، Mac | Windows | ✓ |

**تبحث عن بديل مجاني لـ Vysor؟** Phoneport بديل مجاني ومفتوح المصدر لـ Vysor وAirDroid Cast وApowerMirror وPhone Link، وواجهة رسومية لـ scrcpy بالسرعة نفسها.

<sub>المقارنة مبنية على المعلومات المتاحة للعامة حتى الإصدار v1.0.0. العلامات التجارية مملوكة لأصحابها. وجدت خطأ؟ [افتح بلاغًا (issue)](https://github.com/manemaidinferno/phoneport-scrcpy-gui/issues).</sub>

<a id="use-cases"></a>
## حالات الاستخدام

### اعرض شاشة هاتفك على اللابتوب دون تثبيت تطبيق
يتواصل Phoneport مع الهاتف عبر `adb`، وهي القناة نفسها التي يستخدمها Android Studio. لا يُثبَّت أي شيء من متجر Play ولا يبقى أي شيء قيد التشغيل بعد قطع الاتصال: يُنسخ خادم scrcpy إلى مجلد مؤقت ويُحذف عند انتهاء الجلسة.

### عرض شاشة أندرويد بدون روت
العرض والتحكم والصوت والتسجيل ونقل الملفات كلها تعمل على هاتف بنظامه الأصلي مع تفعيل تصحيح أخطاء USB. لا حاجة إلى الروت أبدًا.

### العب ألعاب الجوال على الكمبيوتر بلوحة المفاتيح والماوس
أنشئ خريطة مفاتيح مرة واحدة لكل لعبة، واستفد من شاشة الكمبيوتر الأكبر وتأخير إدخال أقل من البث اللاسلكي. تُمرَّر أذرع التحكم الحقيقية على أندرويد 11 وأحدث.

### استخدم هاتفك ككاميرا ويب
كاميرا الهاتف الحديث تتفوق على معظم كاميرات اللابتوب. اختر *Phoneport Camera* في OBS أو Zoom أو Google Meet أو Teams أو Discord وبدّل العدسات من التطبيق.

### عرض شاشة أندرويد لاسلكيًا
اقرن الهاتف مرة واحدة برمز QR، فيعيد الاتصال عبر Wi-Fi كلما كان الجهازان على الشبكة نفسها. يمنحك Wi-Fi بتردد 5 GHz تأخيرًا يقارب 40–60 ms.

### للمطورين ومختبري الجودة
اعرض أربعة هواتف اختبار، واكتب الإدخال نفسه عليها جميعًا، وثبّت ملف APK جديدًا بإفلاته على النافذة، وسجّل الخلل مع الصوت. يعرض Phoneport الرقم التسلسلي لكل جهاز وإصدار أندرويد ونوع الاتصال.

### العروض التقديمية والعروض التوضيحية والدعم
اعرض تطبيقًا على جهاز عرض أو في مكالمة فيديو، مع إبقاء شاشة الهاتف مطفأة لتوفير البطارية وتجنّب ظهور الإشعارات على الجهاز نفسه.

<a id="faq"></a>
## الأسئلة الشائعة

<details>
<summary><b>هل Phoneport آمن؟</b></summary>

نعم. يعمل Phoneport على جهاز الكمبيوتر ويتواصل مع الهاتف عبر جسر تصحيح الأخطاء الخاص بأندرويد (`adb`). لا يُرفع أي شيء، ولا يوجد حساب ولا قياس عن بُعد. تستخدم الاتصالات اللاسلكية ميزة تصحيح الأخطاء اللاسلكي المشفّرة في أندرويد. الكود مفتوح المصدر وكل إصدار موقّع.
</details>

<details>
<summary><b>هل يحتاج إلى روت؟</b></summary>

لا. كل الميزات تعمل على هاتف بنظامه الأصلي وغير مُروَّت. كل ما تحتاجه هو تفعيل تصحيح أخطاء USB في خيارات المطور.
</details>

<details>
<summary><b>هل أحتاج إلى تثبيت تطبيق على الهاتف؟</b></summary>

لا. عند الاتصال، يرسل Phoneport خادمًا صغيرًا (خادم scrcpy) إلى مجلد مؤقت عبر `adb` ثم يحذفه بعد ذلك. لا يظهر أي شيء في قائمة تطبيقاتك.
</details>

<details>
<summary><b>كم يبلغ زمن التأخير؟</b></summary>

نحو 30–40 ms عبر USB مع الإعداد الجاهز Low latency (تأخير منخفض)، و40–60 ms عبر Wi-Fi بتردد 5 GHz. يعرض شريط الإحصاءات أسفل نافذة العرض الرقم الفعلي مباشرة. الدقة الأقل وترميز H.264 ومنفذ USB 3 تعطي أقل تأخير.
</details>

<details>
<summary><b>Wi-Fi أم USB: أيهما أستخدم؟</b></summary>

USB لأقل تأخير وأعلى معدل بت، كما أنه يشحن الهاتف. وWi-Fi لحرية الحركة؛ استخدم تردد 5 GHz وأبقِ الراوتر قريبًا. ويمكن الجمع بينهما: هاتف عبر USB وآخر عبر Wi-Fi.
</details>

<details>
<summary><b>هل ينقل الصوت؟</b></summary>

نعم، على أندرويد 11 وأحدث. اختر *Playback* (التشغيل) لسماع ما يشغّله الهاتف، أو *Microphone* (الميكروفون) لالتقاط ميكروفون الهاتف. على أندرويد 10 وما قبله يعمل الفيديو لكن الصوت يبقى على الهاتف.
</details>

<details>
<summary><b>كيف أفعّل تصحيح أخطاء USB؟</b></summary>

*الإعدادات ← حول الهاتف* ← اضغط على *رقم الإصدار* سبع مرات حتى تظهر رسالة «أنت الآن مطوّر». ثم *الإعدادات ← النظام ← خيارات المطور* ← فعّل *تصحيح أخطاء USB*. عند توصيل الكابل، اضغط *سماح* على الهاتف.
</details>

<details>
<summary><b>Samsung: خيار تصحيح أخطاء USB رمادي أو الهاتف لا يظهر</b></summary>

على One UI 6 وأحدث، أوقف *الإعدادات ← الأمان والخصوصية ← المانع التلقائي* (Auto Blocker)؛ فهو يحظر أوامر USB. إذا كان الهاتف يشحن فقط، اسحب لوحة الإشعارات للأسفل واضبط USB على *نقل الملفات*. على Windows، ثبّت تعريف USB من Samsung.
</details>

<details>
<summary><b>Xiaomi وRedmi وPOCO: العرض يعمل لكن النقر والكتابة لا يستجيبان</b></summary>

في *خيارات المطور*، فعّل أيضًا *تصحيح أخطاء USB (إعدادات الأمان)*. قد يطلب منك MIUI وHyperOS تسجيل الدخول إلى حساب Mi وإدخال شريحة SIM لتفعيله. على OPPO وrealme وOnePlus (ColorOS)، فعّل *تعطيل مراقبة الأذونات* في خيارات المطور.
</details>

<details>
<summary><b>هل يمكنني اللعب بلوحة المفاتيح والماوس؟ هل يمكن أن يُحظر حسابي؟</b></summary>

نعم، عبر شاشة Keymap (تعيين المفاتيح). يرسل Phoneport أحداث لمس عادية، مثل إصبعك تمامًا، ولا يعدّل اللعبة. بعض الألعاب التنافسية تمنع في شروطها أي نوع من تعيين الإدخال، لذا راجع قواعد اللعبة التي تلعبها.
</details>

<details>
<summary><b>هل يمكنني استخدام هاتفي ككاميرا ويب؟</b></summary>

نعم، على أندرويد 12 وأحدث. افتح *Camera → Webcam* (الكاميرا ← كاميرا الويب) واختر *Phoneport Camera* في تطبيق الفيديو. تعمل في OBS وZoom وGoogle Meet وTeams وDiscord على Windows وmacOS، وعبر v4l2loopback على Linux.
</details>

<details>
<summary><b>هل Phoneport بديل مجاني لـ Vysor؟</b></summary>

نعم. يغطي Phoneport الميزات الرئيسية في Vysor (العرض، والتحكم، والاتصال اللاسلكي، وإفلات الملفات) بدقة كاملة ومعدل إطارات عالٍ وصوت مجانًا، ودون تثبيت تطبيق على الهاتف.
</details>

<a id="roadmap"></a>
## خارطة الطريق

- [x] عرض منخفض التأخير وتحكم (محرك scrcpy 3.1)
- [x] اقتران لاسلكي عبر رمز QR ورمز الاقتران
- [x] جدار متعدد الأجهزة مع الكتابة على الكل
- [x] ملفات تعيين مفاتيح الألعاب
- [x] الكاميرا ككاميرا ويب والشاشة الافتراضية
- [ ] محرر تعيين أذرع التحكم
- [ ] ملفات تعيين مفاتيح مشتركة للألعاب الشائعة
- [ ] الأتمتة: تسجيل الإدخال وإعادة تشغيله على عدة أجهزة
- [ ] متصفح ملفات لتخزين الهاتف
- [ ] الوصول عن بُعد إلى هاتف على شبكة أخرى

صوّت على الميزات في [Discussions](https://github.com/manemaidinferno/phoneport-scrcpy-gui/discussions).

<a id="built-with"></a>
## التقنيات المستخدمة

<p>
<img src="https://img.shields.io/badge/scrcpy-3.1%20server-243052?style=flat-square&labelColor=121a2e&logo=android&logoColor=eef1f8" alt="خادم scrcpy">
<img src="https://img.shields.io/badge/Rust-core-243052?style=flat-square&labelColor=121a2e&logo=rust&logoColor=eef1f8" alt="Rust">
<img src="https://img.shields.io/badge/Tauri-2-243052?style=flat-square&labelColor=121a2e&logo=tauri&logoColor=eef1f8" alt="Tauri">
<img src="https://img.shields.io/badge/React-UI-243052?style=flat-square&labelColor=121a2e&logo=react&logoColor=eef1f8" alt="React">
<img src="https://img.shields.io/badge/FFmpeg-decoding-243052?style=flat-square&labelColor=121a2e&logo=ffmpeg&logoColor=eef1f8" alt="FFmpeg">
<img src="https://img.shields.io/badge/adb-platform--tools%2035-243052?style=flat-square&labelColor=121a2e&logo=android&logoColor=eef1f8" alt="Android platform-tools">
</p>

مصدر تصميم الواجهة موجود في [``](design notes). كل لقطات الشاشة وصور GIF في هذا الملف مولّدة منه.

<a id="contributing"></a>
## المساهمة

نرحب ببلاغات الأخطاء وملفات تعيين المفاتيح والترجمات والكود. اقرأ [CONTRIBUTING.md](CONTRIBUTING.md)، واختر [`good first issue`](https://github.com/manemaidinferno/phoneport-scrcpy-gui/labels/good%20first%20issue)، وانضم إلينا على [Discord](https://github.com/DISCORD_INVITE).

<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/graphs/contributors"><img src="https://contrib.rocks/image?repo=manemaidinferno/phoneport-scrcpy-gui" alt="المساهمون في Phoneport"></a>

### تاريخ النجوم

<a href="https://star-history.com/#manemaidinferno/phoneport-scrcpy-gui&Date">
  <img src="https://api.star-history.com/svg?repos=manemaidinferno/phoneport-scrcpy-gui&type=Date&theme=dark" alt="مخطط تاريخ نجوم Phoneport" width="600">
</a>

<a id="license--credits"></a>
## الرخصة والشكر

يُنشر Phoneport بموجب [رخصة MIT](LICENSE).

Phoneport مبني على [scrcpy](https://github.com/Genymobile/scrcpy) من تطوير Genymobile وRomain Vimont، المرخّص بموجب رخصة Apache 2.0. ملف خادم scrcpy التنفيذي المضمّن مع Phoneport غير معدَّل، وتُرفق رخصته وإشعاره مع كل إصدار (`licenses/scrcpy-LICENSE.txt`). شكرًا لمؤلفي scrcpy والمساهمين فيه. Phoneport مشروع مستقل، وليس تابعًا لـ Genymobile ولا معتمدًا منها.

Android علامة تجارية لشركة Google LLC. أسماء المنتجات الأخرى علامات تجارية لأصحابها.

---

<div align="center">

**إذا كان Phoneport مفيدًا لك، فامنح المستودع نجمة. هذا يساعد الآخرين على العثور على واجهة scrcpy رسومية مجانية.**

<sub>كلمات مفتاحية: واجهة scrcpy رسومية · عرض شاشة أندرويد على الكمبيوتر · التحكم في أندرويد من الكمبيوتر · عرض شاشة الهاتف على Windows · بديل Vysor مجاني · عرض شاشة الهاتف على اللابتوب بدون تطبيق · عرض شاشة أندرويد بدون روت · عرض شاشة أندرويد لاسلكيًا · لعب ألعاب الجوال على الكمبيوتر بالكيبورد · استخدام الهاتف ككاميرا ويب · scrcpy GUI</sub>

</div>

</div>
