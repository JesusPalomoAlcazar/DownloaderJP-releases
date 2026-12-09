# DownloaderJP

Descargador y conversor multimedia para Windows: pega el enlace de un vídeo, una canción o una lista de
reproducción y guárdalo como vídeo (MP4, MKV o WebM) o solo como audio (MP3, M4A, Opus, OGG, FLAC o WAV).
Funciona con YouTube, Vimeo, SoundCloud, X, Instagram, TikTok, Twitch y más de mil sitios, y con enlaces directos
a ficheros como `.mp4` o `.mp3`. También descarga otros ficheros (`.zip`, `.rar`, `.exe`, `.pdf`…) y trae un
editor para unir canciones y quitarles trozos.

Desarrollado por [Jesús Palomo](https://jesuspalomoalcazar.github.io/).

## Qué puedes hacer

- **Elegir formato y calidad:** al analizar un enlace se muestran las resoluciones que ofrece el sitio y el peso
  estimado. Para música puedes elegir la calidad del MP3 o un formato sin pérdida.
- **Carátula y datos de la canción:** se guardan título, artista y carátula dentro del archivo. La carátula se
  puede quitar en cada descarga, en *Opciones avanzadas*.
- **Listas de reproducción:** se descargan todas las pistas de la lista.
- **Opciones avanzadas:** recortar un tramo (solo se descarga esa parte), subtítulos (dentro del vídeo o en un
  `.srt` aparte) y nombre del archivo. El recorte y los subtítulos no se pueden usar con listas.
- **Cola de descargas:** varias descargas a la vez (de 1 a 4; 2 por defecto), con pausa, reanudación, reintento y
  límite de velocidad. Al cerrar el programa la cola se pausa y se recupera la próxima vez que lo abras.
- **Otros ficheros:** los enlaces a `.zip`, `.rar`, `.exe`, `.pdf` y similares se descargan tal cual, con su
  nombre original, y también se pueden pausar y reanudar.
- **Editor de música:** arrastra una o varias canciones, mira su forma de onda, selecciona y elimina los trozos que
  no quieras, cambia el orden y escúchalas. Después se guardan todas unidas en un solo archivo (MP3, M4A, FLAC,
  WAV, OGG u OPUS).
- **Canciones de Spotify:** Spotify está protegido y no se puede descargar, pero con **Buscar en fuentes sin DRM**
  DownloaderJP busca la misma grabación en YouTube y le pone el título, el artista y la carátula de Spotify
  (solo canciones sueltas, no álbumes ni listas).
- **Vídeos que piden iniciar sesión:** puede usar la sesión de tu navegador (Firefox, Chrome o Edge) sin que
  escribas contraseñas. Las cookies se leen en tu equipo y no salen de él. Firefox es el que mejor funciona;
  Chrome y Edge tienen que estar cerrados al descargar.

## Descarga

Descarga `DownloaderJP.exe` de la última versión en
[Releases](https://github.com/JesusPalomoAlcazar/DownloaderJP-releases/releases/latest).
DownloaderJP avisa automáticamente cuando hay una versión nueva.

**No requiere instalación** ni tener .NET instalado: guarda `DownloaderJP.exe` donde quieras y ábrelo. Por eso no
aparece en el menú Inicio ni en «Aplicaciones instaladas»; si quieres, crea tú un acceso directo.

**La primera vez necesita Internet** para descargar las herramientas que usa: yt-dlp (motor de descarga), FFmpeg
(conversor) y Deno (componente para YouTube). Se bajan de sus publicaciones oficiales en GitHub y se comprueban
antes de usarlas. El motor de descarga se actualiza solo al iniciar, como mucho una vez al día (se puede
desactivar en *Ajustes*).

Las descargas se guardan por defecto en tu carpeta *Descargas*, dentro de `DownloaderJP`.

- **Actualizar:** descarga la versión nueva y sustituye el `.exe` anterior.
- **Desinstalar:** borra `DownloaderJP.exe`. Si quieres eliminarlo todo, borra también las carpetas
  `%LocalAppData%\DownloaderJP` (herramientas descargadas) y `%AppData%\DownloaderJP` (ajustes y cola de
  descargas). Tus archivos descargados no se borran.

## Aviso importante: el programa no está firmado

DownloaderJP **no está firmado digitalmente**: firmar un programa requiere un certificado de pago que por ahora
este proyecto no tiene. Por eso Windows no reconoce al editor y puede mostrar avisos o bloquearlo. Esto no
significa que contenga virus, pero solo deberías ejecutarlo si confías en el origen: descárgalo únicamente desde
esta página.

### Si aparece «Windows protegió su PC» (SmartScreen)

1. Pulsa **Más información**.
2. Pulsa **Ejecutar de todas formas**.

Este aviso puede aparecer de nuevo con cada versión nueva.

### Si Windows bloquea el programa sin opción de ejecutarlo (Smart App Control)

Si tienes **Smart App Control** activado, Windows bloquea los programas sin firmar y no ofrece forma de ejecutarlos.
La única manera de usar DownloaderJP es desactivarlo:

*Seguridad de Windows → Control de aplicaciones y navegador → Configuración de Smart App Control → Desactivado*

**Antes de hacerlo, ten en cuenta:**

- Es una protección de seguridad de Windows; desactivarla es decisión tuya.
- En algunas versiones de Windows, **una vez desactivado no se puede volver a activar sin reinstalar Windows**.
- Microsoft Defender y SmartScreen siguen funcionando aunque lo desactives.

## Uso responsable

Descarga solo contenido propio, libre o del que tengas permiso. DownloaderJP **no salta protecciones anticopia
(DRM)**: Netflix, Spotify, Disney+ y similares no se pueden descargar.

## Licencias

DownloaderJP usa [yt-dlp](https://github.com/yt-dlp/yt-dlp) (Unlicense), [FFmpeg](https://ffmpeg.org/) (GPL) y
[Deno](https://deno.com/) (MIT), que no van dentro del `.exe`: se descargan aparte la primera vez.
