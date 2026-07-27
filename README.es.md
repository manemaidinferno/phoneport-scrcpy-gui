<div align="center">

<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Phoneport: interfaz gráfica de scrcpy gratuita para duplicar y controlar la pantalla de Android en Windows, macOS y Linux">
</a>

<h1>Phoneport: interfaz gráfica de scrcpy gratuita para duplicar la pantalla de Android en Windows, macOS y Linux</h1>

<p>
<b>Duplica tu Android en la PC</b> y <b>contrólalo con teclado y mouse</b>: ~35 ms de latencia, hasta 120 fps, audio, grabación, vinculación inalámbrica con código QR e instalación de APK arrastrando y soltando.<br>
Basado en el motor de código abierto scrcpy. Sin root, sin instalar nada en el teléfono, sin cuenta y sin anuncios.
</p>

<p>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest"><img src="https://img.shields.io/github/v/release/manemaidinferno/phoneport-scrcpy-gui?style=flat-square&labelColor=121a2e&color=4f7dff&label=versi%C3%B3n" alt="Última versión de Phoneport"></a>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/stargazers"><img src="https://img.shields.io/github/stars/manemaidinferno/phoneport-scrcpy-gui?style=flat-square&labelColor=121a2e&color=243052&label=estrellas" alt="Estrellas en GitHub"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-243052?style=flat-square&labelColor=121a2e" alt="Licencia MIT"></a>
<img src="https://img.shields.io/badge/plataforma-Windows%20%7C%20macOS%20%7C%20Linux-243052?style=flat-square&labelColor=121a2e" alt="Windows, macOS, Linux">
<img src="https://img.shields.io/badge/Android-5.0%2B-243052?style=flat-square&labelColor=121a2e&logo=android&logoColor=eef1f8" alt="Android 5.0 o posterior">
<a href="https://github.com/DISCORD_INVITE"><img src="https://img.shields.io/discord/?style=flat-square&labelColor=121a2e&color=243052&label=discord&logo=discord&logoColor=eef1f8" alt="Únete al Discord de Phoneport"></a>
</p>

<p>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest/download/phoneport-scrcpy-gui.zip"><img src="https://img.shields.io/badge/Descargar%20para-Windows-4f7dff?style=for-the-badge&labelColor=121a2e&logo=windows&logoColor=white" alt="Descargar Phoneport para duplicar la pantalla de Android en Windows" height="38"></a>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest/download/phoneport-scrcpy-gui.zip"><img src="https://img.shields.io/badge/Descargar%20para-macOS-1a2440?style=for-the-badge&labelColor=121a2e&logo=apple&logoColor=white" alt="Descargar Phoneport para duplicar la pantalla de Android en macOS" height="38"></a>
<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest/download/phoneport-scrcpy-gui.zip"><img src="https://img.shields.io/badge/Descargar%20para-Linux-1a2440?style=for-the-badge&labelColor=121a2e&logo=linux&logoColor=white" alt="Descargar Phoneport para duplicar la pantalla de Android en Linux" height="38"></a>
</p>

<p>
<a href="README.md">English</a> · <b>Español</b> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="#funciones">Funciones</a> ·
<a href="#descarga-e-instalación">Instalación</a> ·
<a href="#phoneport-vs-scrcpy-vysor-airdroid-cast-apowermirror-phone-link-qtscrcpy">Comparativa</a> ·
<a href="#preguntas-frecuentes">Preguntas frecuentes</a>
</p>

<img src="assets/gifs/wireless-qr-connect.gif" width="92%" alt="Demostración de Phoneport: vincula un teléfono Android por Wi-Fi escaneando un código QR y la pantalla del teléfono se duplica en la PC">

</div>

Phoneport es una interfaz gráfica (GUI) de scrcpy gratuita y de código abierto para Windows, macOS y Linux que duplica la pantalla de tu teléfono Android en tu PC y te permite controlarlo con teclado y mouse.

## De un vistazo

| | **Phoneport** |
|---|---|
| Qué es | App de escritorio (interfaz gráfica de scrcpy) para duplicar y controlar la pantalla de Android desde una computadora |
| Precio | Gratis: sin marca de agua, sin límite de tiempo, sin versión de pago |
| Licencia | MIT · incluye el servidor de scrcpy sin modificar (Apache-2.0) |
| Plataformas | Windows 10 / 11 (x64, ARM64) · macOS 12+ · Linux (x86_64, arm64) · teléfono: Android 5.0+ |
| Funciona sin conexión / datos | Sí. Se ejecuta en tu computadora a través de `adb`; no se sube nada, sin cuenta, sin telemetría |
| En el teléfono | Sin root y sin app que instalar: el servidor de scrcpy se copia a una carpeta temporal y se elimina al terminar la sesión |
| Funciones principales | Duplicación con ~35 ms a hasta 120 fps · audio · vinculación inalámbrica por QR · instalación de APK arrastrando y soltando · grabación · asignación de teclas para juegos · teléfono como webcam · varios dispositivos a la vez |
| Alternativa a | Vysor, AirDroid Cast, ApowerMirror, Phone Link; una interfaz gráfica para scrcpy |
| Versión | 1.0.0 (motor scrcpy 3.1) |

---

## Índice

- [¿Por qué Phoneport?](#por-qué-phoneport)
- [Funciones](#funciones)
- [Capturas de pantalla](#capturas-de-pantalla)
- [Descarga e instalación](#descarga-e-instalación)
- [Inicio rápido (2 minutos)](#inicio-rápido-2-minutos)
- [Phoneport vs scrcpy, Vysor, AirDroid Cast, ApowerMirror, Phone Link, QtScrcpy](#phoneport-vs-scrcpy-vysor-airdroid-cast-apowermirror-phone-link-qtscrcpy)
- [Casos de uso](#casos-de-uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Hoja de ruta](#hoja-de-ruta)
- [Hecho con](#hecho-con)
- [Cómo contribuir](#cómo-contribuir)
- [Licencia y créditos](#licencia-y-créditos)

## ¿Por qué Phoneport?

scrcpy es la forma más rápida de duplicar Android en una computadora, pero es una herramienta de línea de comandos. Las alternativas más amigables instalan una app en tu teléfono, limitan la versión gratuita a baja resolución o exigen una cuenta. **Phoneport pone el motor de scrcpy detrás de una app de escritorio de verdad.**

- **Rápido.** El mismo flujo de baja latencia que scrcpy: unos 35 ms por USB, 1080p a hasta 120 fps, decodificación por hardware.
- **Nada en el teléfono.** Sin app, sin root, sin cuenta. Lo único que activas es la depuración por USB.
- **Todo a un clic.** Vinculación inalámbrica con código QR, arrastrar y soltar archivos, grabación, asignación de teclas y perfiles predefinidos en lugar de opciones de línea de comandos.
- **Gratis y de código abierto (MIT).** Sin marca de agua, sin límite de tiempo, sin versión de pago. Funciona sin conexión.

## Funciones

<table>
<tr>
<td width="50%" valign="top">

### Duplicación de baja latencia y control total
Ve tu teléfono en la PC en tiempo real y úsalo con tu **mouse y teclado**: haz clic para tocar, desplázate, arrastra, escribe con un teclado físico, copia y pega en ambas direcciones. Un panel flotante te da Inicio, Atrás, Recientes, volumen, rotar y captura de pantalla, cada uno con su atajo (<kbd>Alt</kbd> + <kbd>H</kbd>, <kbd>Alt</kbd> + <kbd>B</kbd>, etc.). **El audio se transmite** desde el teléfono en Android 11 y posteriores.

</td>
<td width="50%"><img src="assets/screenshots/android-screen-mirroring-pc.png" alt="Phoneport duplicando un teléfono Android en una PC con Windows, con panel de control, tarjeta para soltar archivos y estadísticas de 120 fps y 34 ms"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/wireless-pairing-qr.png" alt="Duplicación inalámbrica de Android: vincula un teléfono por Wi-Fi con un código QR o un código de vinculación de seis dígitos"></td>
<td width="50%" valign="top">

### Vinculación inalámbrica con código QR
Olvídate de `adb pair` y de los números de puerto. Abre *Depuración inalámbrica* (*Wireless debugging*) en el teléfono, escanea el código QR de la pantalla y Phoneport se conecta y recuerda el dispositivo. Si no tienes la cámara a mano, también puedes usar un código de vinculación de seis dígitos o una lista de teléfonos encontrados en tu red. Funciona con Android 11 y posteriores.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Arrastra y suelta archivos, instala APK
Suelta un **APK** sobre la pantalla duplicada para instalarlo, o suelta cualquier otro archivo para copiarlo a `Download`. El progreso se muestra en el propio teléfono y puedes poner varios archivos en cola. Muy práctico para probar compilaciones e instalar apps manualmente sin andar conectando y desconectando cables.

</td>
<td width="50%"><img src="assets/gifs/drag-drop-apk-install.gif" alt="Arrastra un archivo APK desde la PC al teléfono Android duplicado y se instala con un anillo de progreso"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/game-keymap-overlay.gif" alt="Juega juegos de celular en la PC con teclado y mouse: WASD, Espacio y apuntado con el mouse asignados a los controles táctiles en pantalla"></td>
<td width="50%" valign="top">

### Teclado y mouse para juegos de celular
Asigna teclas a los controles en pantalla: **WASD** al joystick, **Espacio** para saltar, el **mouse** para apuntar y disparar. Coloca las fichas de teclas arrastrándolas sobre el juego, guarda un perfil por juego y cambia de perfil con un clic. <kbd>Alt</kbd> libera el mouse.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Muchos dispositivos a la vez
Duplica varios teléfonos uno al lado del otro, cada uno con su propio perfil de calidad y conexión (USB o Wi-Fi). **Type on all** envía el mismo texto y las mismas teclas a todos los dispositivos a la vez, lo cual es útil para QA, pruebas de apps y para configurar un lote de teléfonos.

</td>
<td width="50%"><img src="assets/screenshots/multi-device-mirroring.png" alt="Duplica varios teléfonos Android a la vez en una sola PC y escribe en todos al mismo tiempo"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/screen-recording.gif" alt="Graba la pantalla de Android con audio desde la PC y guárdala como archivo MP4"></td>
<td width="50%" valign="top">

### Grabación de pantalla y capturas
Graba la pantalla del teléfono **con audio** en MP4 o MKV con un clic (<kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd>), sin app de grabación y sin el indicador en la barra de estado del teléfono. Las capturas de pantalla se guardan a resolución completa.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Usa tu teléfono como webcam o como segunda pantalla
Convierte la cámara del teléfono en **Phoneport Camera**, una webcam virtual para OBS, Zoom, Google Meet, Teams y Discord (Android 12 y posteriores). O abre una **pantalla virtual** en el teléfono y ejecuta apps ahí mientras la pantalla del propio teléfono queda libre.

</td>
<td width="50%"><img src="assets/screenshots/phone-as-webcam.png" alt="Usa un teléfono Android como webcam en la PC para OBS, Zoom y Google Meet"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/settings-low-latency.png" alt="Ajustes de transmisión de Phoneport: perfiles de baja latencia, equilibrado y calidad, códecs H.264, H.265 y AV1, tasa de bits y velocidad de fotogramas"></td>
<td width="50%" valign="top">

### Perfiles predefinidos en lugar de opciones de línea de comandos
Elige **Low latency**, **Balanced** o **Quality**, o configura tú mismo el códec (H.264, H.265, AV1), la tasa de bits, la velocidad de fotogramas y la fuente de audio. Cada dispositivo guarda sus propios ajustes. Otras opciones: apagar la pantalla del teléfono mientras se duplica, mantenerlo activo, sincronizar el portapapeles, siempre visible, pantalla completa.

</td>
</tr>
</table>

## Capturas de pantalla

<table>
<tr>
<td><img src="assets/screenshots/android-screen-mirroring-pc.png" alt="Duplicación de pantalla de Android en la PC"></td>
<td><img src="assets/screenshots/multi-device-mirroring.png" alt="Duplicación de varios dispositivos Android"></td>
<td><img src="assets/screenshots/wireless-pairing-qr.png" alt="Vinculación inalámbrica con código QR"></td>
</tr>
<tr>
<td align="center"><sub><b>Mirror</b>: control con mouse y teclado</sub></td>
<td align="center"><sub><b>Devices</b>: escribir en todos</sub></td>
<td align="center"><sub><b>Pair</b>: código QR por Wi-Fi</sub></td>
</tr>
<tr>
<td><img src="assets/screenshots/game-keymapping-keyboard-mouse.png" alt="Asignación de teclas para juegos con teclado y mouse"></td>
<td><img src="assets/screenshots/phone-as-webcam.png" alt="Teléfono como webcam"></td>
<td><img src="assets/screenshots/settings-low-latency.png" alt="Ajustes de transmisión de baja latencia"></td>
</tr>
<tr>
<td align="center"><sub><b>Keymap</b>: juega juegos de celular en la PC</sub></td>
<td align="center"><sub><b>Camera</b>: teléfono como webcam</sub></td>
<td align="center"><sub><b>Settings</b>: perfiles y códecs</sub></td>
</tr>
</table>

## Descarga e instalación

| Sistema operativo | Paquete | Comando / enlace |
|---|---|---|
| **Windows 10 / 11** (x64, ARM64) | Instalador `.exe` · Portable `.zip` | [Phoneport-Setup-1.0.0-x64.exe](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest) |
| | winget | `winget install Phoneport.Phoneport` |
| | Scoop | `scoop bucket add extras && scoop install phoneport` |
| **macOS 12+** (Apple Silicon e Intel) | `.dmg` universal | [Phoneport-1.0.0-universal.dmg](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest) |
| | Homebrew | `brew install --cask phoneport` |
| **Linux** (x86_64, arm64) | AppImage · `.deb` · Flatpak | [Phoneport-1.0.0-x86_64.AppImage](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases/latest) · `flatpak install flathub app.phoneport.Phoneport` |

`adb` (platform-tools 35) y el servidor de scrcpy vienen incluidos. Si ya tienes `adb` en tu `PATH`, Phoneport puede usarlo en su lugar (*Settings → About*).

**Requisitos**

| | Mínimo | Notas |
|---|---|---|
| Teléfono | Android 5.0 (API 21) | Depuración por USB activada. Sin root. |
| Transmisión de audio | Android 11 | Fuente de reproducción o de micrófono |
| Vinculación inalámbrica por QR | Android 11 | Android 5–10: conéctalo una vez por USB y luego cambia a Wi-Fi |
| Cámara como webcam | Android 12 | |
| Pantalla virtual | Android 10 | |
| Computadora | Windows 10, macOS 12, Ubuntu 22.04 o similar | Cualquier GPU con decodificación H.264; H.265 / AV1 necesitan soporte por hardware para obtener la mejor latencia |

> Cada versión está firmada e incluye sumas de verificación SHA-256. Descarga solo desde [GitHub Releases](https://github.com/manemaidinferno/phoneport-scrcpy-gui/releases).

## Inicio rápido (2 minutos)

1. **Activa la depuración por USB** en el teléfono: *Ajustes → Acerca del teléfono* (*Settings → About phone*) → toca *Número de compilación* (*Build number*) siete veces → *Ajustes → Sistema → Opciones de desarrollador* (*Developer options*) → *Depuración por USB* (*USB debugging*).
2. **Conecta el teléfono** y toca *Permitir* en el aviso "¿Permitir depuración por USB?" (marca *Permitir siempre desde esta computadora*).
3. **Abre Phoneport.** El teléfono aparece en la barra de dispositivos y empieza la duplicación. Haz clic para tocar y escribe para escribir.

<details>
<summary><b>Conectar por Wi-Fi</b></summary>

1. Teléfono y computadora en la misma red; Android 11 o posterior.
2. Phoneport → *Pair* → *QR code*.
3. En el teléfono: *Opciones de desarrollador → Depuración inalámbrica → Vincular dispositivo con código QR* (*Wireless debugging → Pair device with QR code*) y escanea el código. Listo; la próxima vez el teléfono se reconecta solo.

En Android 10 y versiones anteriores, conéctalo una vez por USB y elige *Switch to Wi-Fi* en el menú del dispositivo.
</details>

<details>
<summary><b>El teléfono no se detecta</b></summary>

- Usa un cable de datos, no uno que solo carga, y prueba otro puerto USB.
- Desbloquea el teléfono y busca el aviso "¿Permitir depuración por USB?".
- Windows: instala el controlador USB del fabricante de tu teléfono si el dispositivo aparece como *Desconocido* en el Administrador de dispositivos.
- Consulta las notas sobre Samsung y Xiaomi en las [preguntas frecuentes](#preguntas-frecuentes).
</details>

## Phoneport vs scrcpy, Vysor, AirDroid Cast, ApowerMirror, Phone Link, QtScrcpy

| | **Phoneport** | scrcpy | Vysor | AirDroid Cast | ApowerMirror | Phone Link | QtScrcpy |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Precio | **Gratis (MIT)** | Gratis | Freemium | Freemium | Freemium | Gratis | Gratis |
| App gráfica | ✓ | línea de comandos | ✓ | ✓ | ✓ | ✓ | ✓ |
| Nada que instalar en el teléfono | ✓ | ✓ | — | — | — | — | ✓ |
| 1080p+ y alta velocidad de fotogramas gratis | ✓ | ✓ | de pago | de pago | de pago | — | ✓ |
| Transmisión de audio | ✓ | ✓ | de pago | ✓ | ✓ | parcial | — |
| Vinculación inalámbrica con código QR | ✓ | manual | de pago | ✓ | ✓ | ✓ | manual |
| Varios dispositivos a la vez | ✓ | ✓ | ✓ | de pago | parcial | — | ✓ |
| Asignación de teclas para juegos | ✓ | — | — | — | parcial | — | ✓ |
| Instalación de APK arrastrando y soltando | ✓ | ✓ | ✓ | — | — | — | ✓ |
| Grabación de pantalla | ✓ | ✓ | — | ✓ | ✓ | — | ✓ |
| Teléfono como webcam | ✓ | solo Linux | — | — | — | Windows 11 | — |
| Código abierto | ✓ | ✓ | — | — | — | — | ✓ |
| Windows, macOS y Linux | ✓ | ✓ | ✓ | Win, Mac | Win, Mac | Windows | ✓ |

**¿Buscas una alternativa gratuita a Vysor?** Phoneport es una alternativa gratuita y de código abierto a Vysor, AirDroid Cast, ApowerMirror y Phone Link, y una interfaz gráfica para scrcpy con la misma velocidad.

<sub>Comparativa basada en información pública disponible a la fecha de la v1.0.0. Las marcas pertenecen a sus respectivos dueños. ¿Encontraste un error? [Abre un issue](https://github.com/manemaidinferno/phoneport-scrcpy-gui/issues).</sub>

## Casos de uso

### Duplica tu teléfono en una laptop sin instalar ninguna app
Phoneport se comunica con el teléfono a través de `adb`, el mismo canal que usa Android Studio. No se instala nada desde Play Store y nada sigue ejecutándose después de desconectar: el servidor de scrcpy se copia a una carpeta temporal y se elimina al terminar la sesión.

### Duplicar la pantalla de Android sin root
La duplicación, el control, el audio, la grabación y la transferencia de archivos funcionan en un teléfono de fábrica con la depuración por USB activada. Nunca se necesita root.

### Juega juegos de celular en la PC con teclado y mouse
Crea una asignación de teclas una vez por juego y aprovecha la pantalla más grande de la PC y un retraso de entrada menor que con una transmisión. Los gamepads físicos se transmiten al teléfono en Android 11 y posteriores.

### Usa tu teléfono como webcam
La cámara de un teléfono moderno supera a la mayoría de las webcams de laptop. Elige *Phoneport Camera* en OBS, Zoom, Google Meet, Teams o Discord y cambia de lente desde la app.

### Duplicación inalámbrica de Android
Vincúlalo una vez con código QR y el teléfono se reconecta por Wi-Fi siempre que ambos dispositivos estén en la misma red. Con Wi-Fi de 5 GHz la latencia es de unos 40–60 ms.

### Para desarrolladores y testers de QA
Duplica cuatro teléfonos de prueba, escribe la misma entrada en todos, instala un APK nuevo soltándolo sobre la ventana y graba el bug con audio. Phoneport muestra el número de serie, la versión de Android y la conexión de cada dispositivo.

### Presentaciones, demos y soporte
Muestra una app en un proyector o en una videollamada, con la pantalla del teléfono apagada para ahorrar batería y evitar que aparezcan notificaciones en el propio dispositivo.

## Preguntas frecuentes

<details>
<summary><b>¿Phoneport es seguro?</b></summary>

Sí. Phoneport se ejecuta en tu computadora y se comunica con el teléfono a través del puente de depuración propio de Android (`adb`). No se sube nada, no hay cuenta ni telemetría. Las conexiones inalámbricas usan la depuración inalámbrica cifrada de Android. El código es abierto y cada versión está firmada.
</details>

<details>
<summary><b>¿Necesita root?</b></summary>

No. Todas las funciones trabajan en un teléfono de fábrica, sin root. Solo tienes que activar la depuración por USB en las Opciones de desarrollador.
</details>

<details>
<summary><b>¿Tengo que instalar una app en el teléfono?</b></summary>

No. Phoneport envía un pequeño servidor (el servidor de scrcpy) a una carpeta temporal a través de `adb` cuando te conectas y lo elimina después. No aparece nada en tu lista de apps.
</details>

<details>
<summary><b>¿Cuánta latencia hay?</b></summary>

Unos 30–40 ms por USB con el perfil *Low latency*, y 40–60 ms por Wi-Fi de 5 GHz. El indicador de estadísticas debajo de la pantalla duplicada muestra el valor en vivo. Una resolución más baja, H.264 y un puerto USB 3 dan la menor latencia.
</details>

<details>
<summary><b>¿Wi-Fi o USB: cuál debo usar?</b></summary>

USB para la menor latencia y la mayor tasa de bits, y además carga el teléfono. Wi-Fi para moverte con libertad; usa 5 GHz y mantén el router cerca. Puedes combinar ambos: un teléfono por USB y otro por Wi-Fi.
</details>

<details>
<summary><b>¿Transmite el audio?</b></summary>

Sí, en Android 11 y posteriores. Elige *Playback* para escuchar lo que reproduce el teléfono, o *Microphone* para capturar el micrófono del teléfono. En Android 10 y versiones anteriores el video funciona, pero el audio se queda en el teléfono.
</details>

<details>
<summary><b>¿Cómo activo la depuración por USB?</b></summary>

*Ajustes → Acerca del teléfono* → toca *Número de compilación* siete veces hasta que veas "Ya eres desarrollador". Luego ve a *Ajustes → Sistema → Opciones de desarrollador* → activa *Depuración por USB*. Cuando conectes el cable, toca *Permitir* en el teléfono.
</details>

<details>
<summary><b>Samsung: la depuración por USB aparece en gris o el teléfono no se detecta</b></summary>

En One UI 6 y posteriores, desactiva *Ajustes → Seguridad y privacidad → Bloqueador automático* (*Auto Blocker*); bloquea los comandos por USB. Si el teléfono solo carga, desliza hacia abajo el panel de notificaciones y configura el USB en *Transferir archivos*. En Windows, instala el controlador USB de Samsung.
</details>

<details>
<summary><b>Xiaomi, Redmi, POCO: la duplicación funciona, pero los clics y la escritura no hacen nada</b></summary>

En *Opciones de desarrollador*, activa también *Depuración por USB (ajustes de seguridad)* (*USB debugging (Security settings)*). MIUI y HyperOS pueden pedirte que inicies sesión en una cuenta Mi e insertes una tarjeta SIM para activarla. En OPPO, realme y OnePlus (ColorOS), activa *Desactivar supervisión de permisos* (*Disable permission monitoring*) en las Opciones de desarrollador.
</details>

<details>
<summary><b>¿Puedo jugar con teclado y mouse? ¿Me pueden banear?</b></summary>

Sí, con la pantalla *Keymap*. Phoneport envía eventos táctiles normales, igual que tu dedo, y no modifica el juego. Algunos juegos competitivos prohíben cualquier asignación de entrada en sus términos, así que revisa las reglas del juego que juegas.
</details>

<details>
<summary><b>¿Puedo usar mi teléfono como webcam?</b></summary>

Sí, en Android 12 y posteriores. Abre *Camera → Webcam* y elige *Phoneport Camera* en tu app de video. Funciona en OBS, Zoom, Google Meet, Teams y Discord en Windows y macOS, y a través de v4l2loopback en Linux.
</details>

<details>
<summary><b>¿Phoneport es una alternativa gratuita a Vysor?</b></summary>

Sí. Phoneport cubre las funciones principales de Vysor (duplicación, control, conexión inalámbrica, soltar archivos) con resolución completa, alta velocidad de fotogramas y audio gratis, y sin instalar una app en el teléfono.
</details>

## Hoja de ruta

- [x] Duplicación y control de baja latencia (motor scrcpy 3.1)
- [x] Vinculación inalámbrica con código QR y código de vinculación
- [x] Muro de varios dispositivos con *Type on all*
- [x] Perfiles de asignación de teclas para juegos
- [x] Cámara como webcam y pantalla virtual
- [ ] Editor de asignación para gamepads
- [ ] Perfiles de asignación de teclas compartidos para juegos populares
- [ ] Automatización: grabar y reproducir entradas en varios dispositivos
- [ ] Explorador de archivos para el almacenamiento del teléfono
- [ ] Acceso remoto a un teléfono en otra red

Vota por funciones en [Discussions](https://github.com/manemaidinferno/phoneport-scrcpy-gui/discussions).

## Hecho con

<p>
<img src="https://img.shields.io/badge/scrcpy-servidor%203.1-243052?style=flat-square&labelColor=121a2e&logo=android&logoColor=eef1f8" alt="Servidor de scrcpy">
<img src="https://img.shields.io/badge/Rust-n%C3%BAcleo-243052?style=flat-square&labelColor=121a2e&logo=rust&logoColor=eef1f8" alt="Rust">
<img src="https://img.shields.io/badge/Tauri-2-243052?style=flat-square&labelColor=121a2e&logo=tauri&logoColor=eef1f8" alt="Tauri">
<img src="https://img.shields.io/badge/React-interfaz-243052?style=flat-square&labelColor=121a2e&logo=react&logoColor=eef1f8" alt="React">
<img src="https://img.shields.io/badge/FFmpeg-decodificaci%C3%B3n-243052?style=flat-square&labelColor=121a2e&logo=ffmpeg&logoColor=eef1f8" alt="FFmpeg">
<img src="https://img.shields.io/badge/adb-platform--tools%2035-243052?style=flat-square&labelColor=121a2e&logo=android&logoColor=eef1f8" alt="Android platform-tools">
</p>

El código fuente del diseño de la interfaz está en [``](design notes). Todas las capturas y GIF de este README se generan a partir de él.

## Cómo contribuir

Los reportes de errores, perfiles de asignación de teclas, traducciones y código son bienvenidos. Lee [CONTRIBUTING.md](CONTRIBUTING.md), elige un [`good first issue`](https://github.com/manemaidinferno/phoneport-scrcpy-gui/labels/good%20first%20issue) y únete a nosotros en [Discord](https://github.com/DISCORD_INVITE).

<a href="https://github.com/manemaidinferno/phoneport-scrcpy-gui/graphs/contributors"><img src="https://contrib.rocks/image?repo=manemaidinferno/phoneport-scrcpy-gui" alt="Colaboradores de Phoneport"></a>

### Historial de estrellas

<a href="https://star-history.com/#manemaidinferno/phoneport-scrcpy-gui&Date">
  <img src="https://api.star-history.com/svg?repos=manemaidinferno/phoneport-scrcpy-gui&type=Date&theme=dark" alt="Gráfico del historial de estrellas de Phoneport" width="600">
</a>

## Licencia y créditos

Phoneport se publica bajo la [Licencia MIT](LICENSE).

Phoneport está construido sobre [scrcpy](https://github.com/Genymobile/scrcpy), de Genymobile y Romain Vimont, con licencia Apache License 2.0. El binario del servidor de scrcpy incluido en Phoneport no está modificado, y su licencia y aviso se incluyen en cada versión (`licenses/scrcpy-LICENSE.txt`). Gracias a los autores y colaboradores de scrcpy. Phoneport es un proyecto independiente y no está afiliado ni respaldado por Genymobile.

Android es una marca comercial de Google LLC. Los demás nombres de productos son marcas comerciales de sus respectivos dueños.

---

<div align="center">

**Si Phoneport te resulta útil, dale una estrella al repositorio. Ayuda a que otras personas encuentren una interfaz gráfica de scrcpy gratuita.**

<sub>Palabras clave: interfaz gráfica de scrcpy · duplicar pantalla Android en PC · controlar Android desde la PC · duplicar Android en Windows · alternativa gratuita a Vysor · duplicar el celular en la laptop sin app · espejo de pantalla Android sin root · duplicación inalámbrica de Android · jugar juegos de celular en PC con teclado y mouse · usar el celular como webcam</sub>

</div>
