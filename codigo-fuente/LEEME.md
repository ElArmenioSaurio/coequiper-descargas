# Código fuente de lo que va con licencia GPL

Las apps de la suite Coequiper (Coequiper, Diameter, Quentin y Cue) llevan **FFmpeg** como un programa aparte, sin cambios,
armado con la licencia **GPL versión 3** (ver `LICENCIA-GPL-3.0.txt`). El armado incluye **x264**, también GPL.

Los binarios salen de [ffmpeg-static b6.1.1](https://github.com/eugeneware/ffmpeg-static/releases/tag/b6.1.1):

| Archivo | Qué es |
|---|---|
| `ffmpeg-6.1.1.tar.xz` | El código de FFmpeg 6.1.1 (commit `e38092ef9395d7049f871ef4d5411eb410e283e0`, el mismo del armado de Windows) |
| `x264-0.164.3172-c1c9931.tar.xz` | El código de x264 0.164.3172 (commit `c1c9931dc87289b8aeba78150467f17bdb97d019`) |
| `ffmpeg-windows-armado.txt` | La configuración del armado de Windows (gyan.dev, «essentials») y la versión de cada biblioteca que lleva |
| `SHA256SUMS` | Para verificar los archivos |

El armado de Windows lleva además otras bibliotecas (están en `ffmpeg-windows-armado.txt` con su versión). Si necesitás el código
fuente de cualquiera de ellas, o el de los armados de la Mac, escribí a **soporte@coequiper.com.ar** y te lo mandamos. La oferta vale
durante al menos tres años desde la última versión de la app que lo incluya.

Podés usar, copiar y cambiar FFmpeg y x264 según la GPL 3. Esto no cambia la licencia de las apps de la suite: FFmpeg corre como un
programa aparte.
