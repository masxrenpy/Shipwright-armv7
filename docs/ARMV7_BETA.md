# Ship of Harkinian – Android 32-bit (armv7) beta · FAQ

Unofficial community build. **No game files are included: you need your own legally obtained ROM.**

---

## ES · Preguntas frecuentes

**¿Cómo la instalo?**
1. Si tienes otro Ship of Harkinian instalado (por ejemplo el port original), desinstálalo primero: están firmados con claves distintas. Haz antes una copia de la carpeta `SOH`.
2. Instala el APK de la última release (permite "instalar apps de fuentes desconocidas").
3. Abre la app y concede el permiso de almacenamiento. Se crea la carpeta `/storage/emulated/0/SOH/`.
4. Si la app no encuentra ninguna ROM, te lo dirá: copia tu ROM a esa carpeta (el nombre debe terminar en `.z64`, `.n64` o `.v64`) y pulsa **Retry**.
5. Responde **Sí** a "ROMs found... Would you like to process them?" y espera a que termine la extracción.

**La extracción tarda mucho. ¿Está colgada?**
En teléfonos lentos puede tardar de 15 a 30 minutos. La barra dice "Starting Up" al principio y solo empieza a avanzar cuando termina el primer bloque de archivos. Deja la app abierta, la pantalla encendida y el cargador conectado. Si llevas más de una hora sin avance, abre un Issue con los archivos de `SOH/logs/`.

**No detecta mi ROM.**
Comprueba que está directamente en `/storage/emulated/0/SOH/` (no en una subcarpeta), que la extensión es `.z64`, `.n64` o `.v64`, y que la ROM es una versión compatible. La app ya no abre un selector de archivos: si no encuentra la ROM, te muestra un aviso con la carpeta; copia ahí el archivo y pulsa **Retry**.

**Actualicé la app. ¿Tengo que extraer otra vez?**
Normalmente no: desde la beta 2 la app conserva `oot.o2r` al actualizar. Solo se pedirá extraer de nuevo si una versión lo indica en sus notas.

**Los caminos de tierra desaparecen.**
En esta build el ajuste *Enhancements → Fixes → Graphical Fixes → Fix Vanishing Paths* viene en **No Vanish** por defecto. Puedes cambiarlo en el menú.

**¿Por qué la app baja la resolución o los FPS por sí sola?**
El juego necesita avanzar a 20 "ticks" lógicos por segundo para ir a su velocidad y para que el audio no se corte. Los FPS por encima de 20 se consiguen interpolando fotogramas, y eso (junto con la resolución) cuesta GPU y CPU. Si tu teléfono no da abasto, la app baja la calidad poco a poco (primero la resolución interna al 50 %, luego los FPS hasta 25 y 20) y la vuelve a subir cuando hay margen. **Lo que pones en el menú es el máximo**: la app solo baja desde ahí. En un Redmi 9A (Helio G25) lo normal es acabar en 50 % y 20-25 FPS en las escenas pesadas.

**El audio se corta o va a tirones.**
Casi siempre es porque el juego va por debajo de 20 ticks por segundo. La calidad adaptativa lo evita en la mayoría de los casos. Además, esta versión usa un colchón de audio de unos 100 ms (el original usa 52 ms) y da más prioridad al hilo de audio. Si aun así se corta, crea la carpeta `audio_buf_150` (colchón de 150 ms) o baja tú mismo la resolución interna o los FPS en el menú.

**Carpetas de ajuste (opcionales).**
Crea una carpeta vacía con uno de estos nombres dentro de `SOH`, reinicia la app y bórrala para volver atrás:

| Carpeta | Efecto |
|---|---|
| `adaptive_off` | Desactiva la calidad adaptativa: se usan exactamente tus ajustes. |
| `adaptive_keep_res` | La calidad adaptativa no toca la resolución; solo baja los FPS. |
| `audio_buf_low` | Colchón de audio original (52 ms). |
| `audio_buf_150` | Colchón de audio de 150 ms. |
| `audio_prio_off` | Sin prioridad extra para el hilo de audio. |
| `perf_log` | Registro de rendimiento en `SOH/logs/perf.txt` (para reportes de error). |

**Partes de los modelos no se ven (GPU PowerVR).**
Está arreglado en esta build. Si usas otra GPU y ves algo parecido, crea una carpeta vacía llamada `gfx_nowrap` dentro de `SOH`, reinicia la app y cuéntanos si cambia algo (borra la carpeta para volver al comportamiento normal). La carpeta `gfx_wrap` hace lo contrario.

**¿Cómo uso mods?**
Copia los archivos `.o2r` / `.otr` del mod a la carpeta `SOH` (la app también crea `SOH/mods`; sigue las instrucciones del README original) y actívalos en *Enhancements → Mods*. Muchos mods antiguos no son compatibles con versiones recientes.

**La app se cierra o falla. ¿Qué adjunto al reportarlo?**
Abre un Issue y adjunta, si existen, estos archivos de `SOH/logs/`:
`device-info.txt`, `exit-reasons.txt`, `java-crash.txt`, `native-crash.txt`, `gfx-diag.txt`, `extract-diag.txt`, `java-diag.txt`, `zapd.txt`, `perf.txt` (si activaste `perf_log`) y el `.log` más reciente.

---

## EN · FAQ

**How do I install it?**
1. If another Ship of Harkinian is installed (e.g. the original port), uninstall it first: they are signed with different keys. Back up your `SOH` folder first.
2. Install the APK from the latest release (allow "install unknown apps").
3. Open the app and grant the storage permission. The folder `/storage/emulated/0/SOH/` is created.
4. If the app finds no ROM it will tell you: copy your ROM to that folder (the name must end in `.z64`, `.n64` or `.v64`) and press **Retry**.
5. Answer **Yes** to "ROMs found... Would you like to process them?" and wait for the extraction to finish.

**Extraction takes very long. Is it stuck?**
On slow phones it can take 15 to 30 minutes. The bar says "Starting Up" at first and only moves once the first group of files is done. Keep the app open, the screen on and the charger connected. If there is no progress after an hour, open an Issue with the files from `SOH/logs/`.

**My ROM is not detected.**
Check that it is directly in `/storage/emulated/0/SOH/` (not in a subfolder), that the extension is `.z64`, `.n64` or `.v64`, and that the ROM is a supported version. The app no longer opens a file picker: if it cannot find the ROM it shows a notice with the folder; copy the file there and press **Retry**.

**I updated the app. Do I have to extract again?**
Normally no: since beta 2 the app keeps `oot.o2r` when updating. You will only be asked to extract again if a release says so in its notes.

**Dirt paths vanish.**
In this build *Enhancements → Fixes → Graphical Fixes → Fix Vanishing Paths* defaults to **No Vanish**. You can change it in the menu.

**Why does the app lower the resolution or the FPS by itself?**
The game has to run at 20 logic "ticks" per second to keep its speed and to keep the audio from breaking up. Anything above 20 FPS is achieved by interpolating frames, which (together with the resolution) costs GPU and CPU. If your phone cannot keep up, the app lowers the quality step by step (first the internal resolution to 50 %, then the FPS to 25 and 20) and raises it again when there is room. **What you set in the menu is the maximum**: the app only goes down from there. On a Redmi 9A (Helio G25) it usually ends at 50 % and 20-25 FPS in heavy scenes.

**Audio stutters or breaks up.**
It is almost always because the game runs below 20 ticks per second. Adaptive quality prevents it in most cases. This version also uses an audio buffer of about 100 ms (the original uses 52 ms) and gives the audio thread a higher priority. If it still breaks up, create the folder `audio_buf_150` (150 ms buffer) or lower the internal resolution or the FPS yourself in the menu.

**Tuning folders (optional).**
Create an empty folder with one of these names inside `SOH`, restart the app and delete it to go back:

| Folder | Effect |
|---|---|
| `adaptive_off` | Disables adaptive quality: exactly your settings are used. |
| `adaptive_keep_res` | Adaptive quality does not touch the resolution; it only lowers the FPS. |
| `audio_buf_low` | Original audio buffer (52 ms). |
| `audio_buf_150` | 150 ms audio buffer. |
| `audio_prio_off` | No extra priority for the audio thread. |
| `perf_log` | Performance log in `SOH/logs/perf.txt` (for bug reports). |

**Parts of models are not drawn (PowerVR GPUs).**
Fixed in this build. If you have another GPU and see something similar, create an empty folder named `gfx_nowrap` inside `SOH`, restart the app and tell us whether anything changes (delete the folder to go back to normal). The `gfx_wrap` folder does the opposite.

**How do I use mods?**
Copy the mod's `.o2r` / `.otr` files to the `SOH` folder (the app also creates `SOH/mods`; follow the original README) and enable them in *Enhancements → Mods*. Many old mods are not compatible with recent versions.

**The app closes or fails. What do I attach?**
Open an Issue and attach, if they exist, these files from `SOH/logs/`:
`device-info.txt`, `exit-reasons.txt`, `java-crash.txt`, `native-crash.txt`, `gfx-diag.txt`, `extract-diag.txt`, `java-diag.txt`, `zapd.txt`, `perf.txt` (if you enabled `perf_log`) and the most recent `.log`.
