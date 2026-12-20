🌐 [English](README.md) · **Español** · [Italiano](README.it.md) · [Português](README.pt.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Български](README.bg.md) · [Українська](README.uk.md)

# 🏍️ SmartZT, app no oficial para motos Zontes

[![Última versión](https://img.shields.io/github/v/release/drkbcn/SmartZT)](https://github.com/drkbcn/SmartZT/releases/latest)
[![Descargas](https://img.shields.io/github/downloads/drkbcn/SmartZT/total)](https://github.com/drkbcn/SmartZT/releases)

Una aplicación no oficial para motos Zontes. Se conecta al DVR de la moto por Wi-Fi y al módulo PKE por Bluetooth Low Energy. Funciona en Android, iPhone y iPad.

> 🚀 **Ya disponible: [OpenLauncher](#openlauncher)**, un cuadro de instrumentos totalmente nuevo para tu Zontes, que se instala desde esta app.

| Moto | Cámara | Consumo | Pantalla | Ajustes | Acerca de |
|:-:|:-:|:-:|:-:|:-:|:-:|
| <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-moto.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-camera.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-fuel.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-screen.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-settings.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-about.png" width="130"> |
| <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-moto.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-camera.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-fuel.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-screen.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-settings.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-about.png" width="130"> |

El tema claro, oscuro o del sistema se elige en **Ajustes › Tema**.

## Qué hace

- **Moto**: primero tu moto y su estado de conexión, con un único botón
  **Conectar a la moto**. Los controles de bloquear, desbloquear, tapón de
  combustible y asiento muestran el progreso mientras se envía la orden, y la
  luz ambiental se controla a través del módulo PKE, con el mismo esquema de
  desafío-respuesta AES que la app original.
- **Cámara**: lista y descarga los vídeos y fotos de las cámaras delantera y
  trasera del DVR, y los reproduce en la app.
- **Consumo**: un registro de repostajes con estadísticas de consumo y
  gráficas a lo largo del tiempo.
- **Pantalla**: el estado del cuadro (TFT) y formas de usarlo:
  - **Duplicación de pantalla**: envía la pantalla del móvil al cuadro de la
    moto por Wi-Fi, con frecuencia de imagen y bitrate ajustables.
  - **Android Auto**: muestra Android Auto en el cuadro, para
    apps de mapas y música como Waze o Spotify. Más detalles abajo.
  - **CarPlay** (iOS): proyecta CarPlay en el cuadro y permite controlarlo desde el teléfono.
- **Ajustes del vehículo**: lee y modifica parámetros guardados en la MCU de
  la moto (método de llave, tiempo de autobloqueo, alarma ESS, alarma de freno
  de mano, etc.).
- **Garaje**: gestiona más de una moto y cambia entre ellas.
- **Configuración por QR**: el emparejamiento y las credenciales Wi-Fi se
  configuran escaneando un código QR, igual que en la configuración de la moto
  o del concesionario.
- **Exportar/importar configuración**: copia de seguridad y restauración de la
  configuración de la app mediante un código QR cifrado.
- **Actualizaciones**: la app consulta esta página en busca de versiones
  nuevas (como mucho una vez al día) y te deja descargar, posponer u omitir una
  versión. **Ajustes › Acerca de** también muestra las notas de cada versión.
  Las versiones de Android no caducan nunca.

## OpenLauncher

<p align="center"><a href="https://youtu.be/_W7RLz9z7lI"><img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/openlauncher.png" width="820" alt="OpenLauncher skins"></a></p>

<p align="center">▶️ <b><a href="https://youtu.be/_W7RLz9z7lI">Míralo en acción en YouTube</a></b></p>

**Un cuadro totalmente nuevo para tu Zontes, instalado desde SmartZT.** OpenLauncher es una interfaz nueva y de código abierto para la pantalla TFT de la moto, escrita desde cero. Muestra los mismos datos en vivo que la pantalla de fábrica (velocidad, revoluciones, marcha, gasolina, temperaturas, presión de los neumáticos, luces y avisos, modo de conducción, parcial), y todo lo que aparece en pantalla sale de una **skin**, así que el cuadro puede tener el aspecto que quieras.

- **Solo en RAM, nada que romper.** No se graba nada en la moto: apaga y enciende el contacto y vuelve el cuadro de fábrica, tal cual estaba.
- **Se instala desde la pestaña Pantalla** por la Wi-Fi de la moto, en segundos. Sin concesionario, sin cables y sin actualizar el firmware.
- **7 skins incluidas** (OpenLauncher, Night Line, Twin Dials, Dual View, Cockpit, Race y Break My Wallet (BMW)). Cámbialas en la propia moto o sube las tuyas desde el móvil.
- **Las skins son ficheros sencillos**: relojes, imágenes, tus propias fuentes, animaciones, intros y efectos demoscene de los de antes. Viene con la guía para crear la tuya.
- **Extras**: cronómetro de vueltas que se maneja con ráfagas de las largas (última vuelta, mejor vuelta y diferencia en vivo), cronómetro de 0 a 100 km/h, velocidad máxima y una ventana con la cámara del DVR (todavía en pruebas).

**Se mantiene al día solo.** SmartZT busca una versión nueva de OpenLauncher como mucho una vez al día, la descarga una sola vez y comprueba su checksum SHA-256 antes de enviarla al cuadro; si existe una versión más nueva, nunca se envía una obsoleta. La pantalla muestra la versión instalada y las novedades. La primera vez tienes que leer y aceptar un descargo de responsabilidad: OpenLauncher es para pruebas en circuito cerrado, no para vías públicas, y se ofrece tal cual. Binarios, skins y condiciones completas: [OpenLauncher_ZT](https://github.com/drkbcn/OpenLauncher_ZT).

## Android Auto

El móvil hace de unidad principal del coche: la imagen de Android Auto se
vuelve a codificar para el cuadro y los toques en el cuadro se le envían de
vuelta. El sonido de las indicaciones de navegación y la música sigue saliendo
por el móvil (por ejemplo, hacia el intercomunicador Bluetooth del casco).

- Android Auto tiene que estar instalado, y su *head unit server* de
  desarrollador hay que iniciarlo a mano: abre los ajustes de Android Auto,
  toca **Versión** unas diez veces y luego usa el menú ⋮ › **Start head unit
  server**. La app tiene un acceso directo a esos ajustes. Android no permite
  que otra app lo inicie por ti.
- La pantalla de Android Auto también se abre en el móvil, donde puedes
  tocarla para abrir apps y menús. Un botón ✕ te devuelve a SmartZT sin
  detener la proyección.
- **Probar Android Auto en este móvil** lo ejecuta sin ninguna moto
  conectada.
- El tamaño de imagen (800×480, 1280×720 o 1920×1080) se elige en la pestaña
  Pantalla. Los tamaños más grandes gastan más CPU y batería.
- Los botones del manillar no están soportados: estas motos no los envían.

## CarPlay en iOS

Con iOS 16 o posterior, SmartZT puede proyectar CarPlay en el cuadro mediante el Wi-Fi de la moto. Guarda las credenciales del QR, conéctate al Wi-Fi de la moto cuando se solicite y selecciona **CarPlay → TFT** en la pestaña Pantalla. **CarPlay en el teléfono** abre una vista táctil de la misma sesión; su botón de cierre finaliza la conexión. El botón de compartir de la tarjeta CarPlay permite enviar el registro de diagnóstico.

## iOS

- SmartZT incluye Moto, Cámara, Combustible, Garaje, ajustes del vehículo, configuración por QR, importación y exportación, duplicación de pantalla y CarPlay.
- Android Auto, el HUD de navegación y Wi-Fi Direct no están disponibles en iOS. Si se solicita, conecta el iPhone al Wi-Fi del DVR en Ajustes. La duplicación de pantalla de iOS no admite toques desde el cuadro; la vista de CarPlay en el teléfono sí es táctil.
- Se necesita iOS 15 o posterior; la duplicación de pantalla y CarPlay requieren iOS 16 o posterior. La instalación requiere un Apple ID y un ordenador.

### Instalación en iPhone o iPad (sideloading)

SmartZT no está en la App Store. El `.ipa` de la página de
[Releases](https://github.com/drkbcn/SmartZT/releases) se instala con tu
propio Apple ID usando **[Impactor](https://github.com/claration/Impactor)**,
una herramienta de sideloading gratuita y de código abierto:

1. Descarga `SmartZT-<versión>.ipa` de la última versión.
2. Instala Impactor desde su
   [página de releases](https://github.com/claration/Impactor/releases):
   - **Windows:** instala antes [iTunes](https://support.apple.com/en-us/106372);
     Impactor usa sus drivers para comunicarse con el iPhone.
   - **macOS:** `brew install --cask impactor`, o descárgalo.
   - **Linux:**
     [Flathub](https://flathub.org/apps/dev.khcrysalis.PlumeImpactor).
     Necesita `usbmuxd`, que ya incluyen la mayoría de distribuciones.
3. Conecta el iPhone por USB, desbloquéalo y acepta **Confiar** cuando
   pregunte por el ordenador.
4. Abre Impactor, inicia sesión con tu Apple ID, elige el `.ipa` de SmartZT e
   instálalo.
5. En iOS 16 o posterior, activa **Ajustes › Privacidad y seguridad › Modo de
   desarrollador** (*Settings › Privacy & Security › Developer Mode*) y
   reinicia el móvil cuando lo pida.
6. Si iOS dice que el desarrollador no es de confianza, abre **Ajustes ›
   General › VPN y gestión de dispositivos** (*Settings › General › VPN &
   Device Management*), toca tu Apple ID y pulsa **Confiar**.

**Si Impactor muestra** `An Application Group with Identifier
'group.com.vitapps.smartzt.…' is not available`, vuelve a instalarla: puede
pasar en la primera instalación, y en el segundo intento el grupo ya está
creado.

**Para actualizar**, descarga el `.ipa` nuevo e instálalo encima del actual
de la misma forma.

### Cuánto dura la instalación

| Opción | Sigue abriéndose | Coste | Probado con SmartZT |
|---|---|---|---|
| Apple ID gratuito (Impactor) | 7 días, luego hay que renovarla | Gratis | Sí |
| SideStore (Apple ID gratuito) | 7 días, se renueva en el iPhone | Gratis | No |
| Cuenta de desarrollador de Apple de pago | 1 año | 99 USD al año | No |
| TrollStore | No caduca | Gratis | No (solo iOS antiguos) |

**Apple ID gratuito (7 días).** Apple hace que la app deje de abrirse a los 7
días de firmarla. Renuévala antes o vuelve a instalarla; tu garaje, tus ajustes
y tu registro de repostajes se conservan.

- Impactor puede renovarla por ti: activa su opción de renovación al
  instalarla. En Windows y macOS la renueva en segundo plano mientras el
  ordenador esté encendido y el iPhone en la misma Wi-Fi; en Linux, solo
  mientras el iPhone esté conectado por cable.
- Puede haber como máximo 3 apps instaladas por sideloading a la vez, y solo se
  pueden registrar 10 identificadores de app por semana. SmartZT usa 2: la app y
  su extensión de emisión de pantalla.
- AltStore y Sideloadly funcionan igual, pero aún no se han probado.

**SideStore (7 días, sin ordenador).** [SideStore](https://sidestore.io) vive en
el iPhone y vuelve a firmar tus apps allí mismo, mediante una VPN local en el
propio móvil (LocalDevVPN). Necesitas un ordenador una vez para instalarlo
(Impactor puede hacerlo); a partir de ahí renueva SmartZT cada semana por sí
solo a través de la Wi-Fi. Sigue usando un Apple ID gratuito, así que los
límites de 7 días y 3 apps se mantienen, y SideStore cuenta como una de las 3.

**Cuenta de desarrollador de Apple de pago (1 año).** Con una suscripción al
[Apple Developer Program](https://developer.apple.com/programs/) (99 USD al
año), inicia sesión en Impactor con esa cuenta: la app dura un año (menos si la
suscripción termina antes) y desaparecen los límites de 3 apps y 10
identificadores. Los pasos son los mismos.

**TrollStore (permanente, solo iOS antiguos).**
[TrollStore](https://github.com/opa334/TrollStore) aprovecha un fallo de iOS
para instalar apps que no caducan nunca, sin Apple ID. Apple corrigió el fallo,
así que solo funciona en iOS 14.0 a 16.6.1, 16.7 RC y 17.0, y nunca en 16.7.x ni
en 17.0.1 o posterior. La duplicación de pantalla necesita iOS 16, así que para
la app completa eso significa iOS 16.0 a 16.6.1, 16.7 RC o 17.0. Instala
TrollStore con la guía de
[ios.cfw.guide](https://ios.cfw.guide/installing-trollstore) y abre con él el
`.ipa` de SmartZT. Sin probar: la duplicación de pantalla necesita que la app y
su extensión de emisión compartan datos, y eso puede no funcionar con
TrollStore.

Evita los servicios de pago de "certificados de firma": Apple los revoca a
menudo y la app deja de abrirse sin avisar.

### Duplicación de pantalla en iOS

1. Únete al Wi-Fi de la moto desde la app Ajustes de iOS (SmartZT te muestra
   su nombre y su contraseña) y vuelve a SmartZT.
2. En la pestaña **Pantalla**, inicia la duplicación.
3. En la hoja de emisión de pantalla de iOS, elige **SmartZT** y toca el botón
   para iniciar la emisión.
4. Mantén el móvil desbloqueado. Mientras está bloqueado, el cuadro muestra
   una imagen de "teléfono bloqueado". **Seguir activo con el móvil
   bloqueado** reproduce un audio inaudible para que iOS mantenga viva la
   duplicación; gasta más batería.

## Antes de empezar

El control por BLE (bloquear/desbloquear, asiento, tapón de combustible, luz
ambiental) necesita una clave de cifrado de Zontes de 16 caracteres para
autenticarse con el módulo PKE. Esta clave **no se distribuye con la app**: sin
ella, el control por BLE no funciona.

## Estado

Es un cliente hecho por ingeniería inversa: las tramas BLE, el cifrado y la
API HTTP del DVR se han sacado de la app original, no de documentación
oficial. Puede haber fallos con combinaciones de moto y firmware poco
habituales.

## Instalación

Este repositorio no aloja el código fuente, solo versiones firmadas.

- **Android:** descarga el último APK de la página de
  [Releases](https://github.com/drkbcn/SmartZT/releases) e instálalo encima de
  tu versión actual; tu garaje, tus ajustes y tu registro de repostajes se
  conservan. Las versiones marcadas como *Pre-release* son betas, y la
  comprobación de actualizaciones de la app no las ofrece.
- **iPhone y iPad:** consulta
  [Instalación en iPhone o iPad](#instalación-en-iphone-o-ipad-sideloading).

## Idiomas

Inglés, español, italiano, portugués, francés, alemán, griego, búlgaro y
ucraniano. (El griego, el ucraniano y el búlgaro usan la fuente del sistema.)

## Agradecimientos

Gracias a **crevi666** por probar CarPlay durante su desarrollo.

## Aviso

Este proyecto no está afiliado a Zontes, ni respaldado ni soportado por ella.
Úsalo bajo tu propia responsabilidad.
