# PDX Beacon Studio

*[English](README.md) · [Italiano](README_it.md) · [Deutsch](README_de.md) · [Français](README_fr.md) · Español ·
[Português](README_pt.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Čeština](README_cs.md) ·
[Русский](README_ru.md) · [日本語](README_ja.md) · [中文](README_zh.md)*

**Versión preliminar 0.1.1** · Aplicación para Windows del [ESP32-S3-CAM_PDX DATV Beacon](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon)
· de IZ7PDX · GPL-3.0

Convierte cualquier vídeo o imagen en una carta de ajuste `.bin` para la baliza y la carga en la placa por Wi-Fi o
USB, sin línea de comandos.

> Por ahora la interfaz está en **italiano**: las etiquetas italianas se citan abajo en *cursiva*. Es una versión
> preliminar: por favor, informe de los problemas en Issues.

## Descargar y ejecutar

1. Descargue `PDX_Beacon_Studio_v0.1.1-pre_Windows.zip` desde [Releases](../../releases).
2. Descomprímalo donde quiera y ejecute `PDX_Beacon_Studio.exe`. ffmpeg está incluido: no hay que instalar nada más.

Windows puede avisar de un editor desconocido (la aplicación no está firmada): *Más información → Ejecutar de
todas formas*.

## 1. Crear el `.bin` de la baliza (pestaña *Monoscopio .bin*)

**Inicio.** Sin fuente, la aplicación crea la carta de ajuste estándar (barras de color). El panel derecho reúne
todos los ajustes; la barra *Stima* (estimación) muestra el tamaño frente a los 3 MB del área personalizada.

![Pestaña de carta vacía](docs/img/step1_start.jpg)

**Cargar un vídeo o una imagen.** Arrástrelo al área negra o use *Apri file…* (MP4, MOV, MKV, AVI, JPG, PNG…). La
vista previa muestra el fotograma tal como saldrá al aire. Con el deslizador *Inizio* se elige dónde empieza el
bucle; *Durata del loop* fija su duración (19,2 s × 1–5); *Inquadratura 16:9* rellena recortando (*Riempi*) o
mantiene la imagen entera con bandas negras (*Intero*).

![Vídeo cargado](docs/img/step2_video.jpg)

**Transmisión.** *SR minimo* y *FEC più robusto* son la tasa de símbolos más baja y el FEC más robusto con los que
se transmitirá: de ellos se calcula la tasa de bits del vídeo, así la carta funciona con todos los ajustes iguales
o superiores. La estimación cambia al instante (aquí 500 kS, FEC 1/2 → vídeo 354 kbit/s).

![Tasa de símbolos y FEC](docs/img/step3_sr_fec.jpg)

**Audio.** *Sorgente* (fuente): tono de 1 kHz de la baliza, audio del vídeo (*Audio del video*) o un archivo de
audio (*File audio…*); *Qualità* 32–64 kbit/s.

![Fuente de audio](docs/img/step4_audio.jpg)

**Textos.** *QRZ e frequenza nell'immagine* escribe el indicativo y la frecuencia en la imagen; *Fascia in basso*
añade una franja con el contador de fotogramas (útil para ver fotogramas perdidos en recepción).

![Indicativo, frecuencia y contador](docs/img/step5_texts.jpg)

**Crear.** Pulse *Crea monoscopio .bin*. Al terminar, la línea verde confirma el archivo (aquí H.265, bucle
19,2 s, 480 fotogramas, 0,92 MB: cabe en los 3 MB). *Anteprima* reconstruye el `.bin` en MP4, exactamente lo que
transmitirá la baliza; *Carica sul beacon →* lleva a la pestaña de carga con el archivo ya elegido.

![Carta creada](docs/img/step6_done.jpg)

## 2. Cargarla en la baliza (pestaña *Carica sul beacon*)

La baliza **no debe estar transmitiendo**. Elija cómo se comunica el PC con la placa:

- **Wi-Fi (panel):** conecte el PC al punto de acceso de la baliza `<INDICATIVO>-BEACON` (activo solo con la TX
  parada); la dirección es `192.168.4.1`. Es el camino más rápido. Contraseña de fábrica: `beacon13cm` (se cambia desde el panel).

![Carga por Wi-Fi](docs/img/upload1_wifi.jpg)

- **USB (puerto COM):** conecte el cable al puerto TTL (CH340) de la placa, pulse *Aggiorna porte* y elija el
  puerto (aquí `COM5 USB-SERIAL CH340`). El USB es lento: unos 5 KB/s, ~6 minutos para 2 MB.

![Carga por USB en COM5](docs/img/upload2_usb_com.jpg)

Después:

1. **Lea primero la placa:** *Leggi lo stato della scheda* muestra su contenido (*Sulla scheda*): carta estándar,
   vídeo personalizado, fondo PiP estándar, imagen personalizada.
2. Compruebe el archivo en *File da caricare* (o elíjalo con *Sfoglia…*) y pulse **Carica sul beacon**. Antes de
   sustituir o borrar, la aplicación vuelve a leer la placa y **nombra el archivo que se perderá**.
3. En el panel de la baliza ponga *Monoscopio da trasmettere* = *video personalizzato* (o *immagine
   personalizzata*) y luego **Applica e salva**.

*Cancella video personalizzato* / *Cancella immagine personalizzata* borran los archivos personalizados; la carta
estándar y el fondo PiP estándar están protegidos.

![Estado de la placa leído por USB](docs/img/upload3_board_status.jpg)

## La ranura microSD

![Parte trasera de la placa con la ranura microSD](docs/img/board_back_microsd.jpg)

En la parte trasera de la placa hay una ranura microSD. **El firmware de la baliza aún no la usa**: las cartas
están en la flash interna, con sitio para un vídeo personalizado (hasta 3 MB) y una imagen personalizada, así que
cada carga sustituye a la anterior. Guardar varios vídeos en la microSD y elegir desde el panel una lista para
transmitir en rotación se está estudiando para un futuro firmware.

## Ejecutar desde el código fuente

```
cd tools
python -m venv .venv
.venv\Scripts\python -m pip install -r ..\requirements.txt
.venv\Scripts\python studio\pdx_studio.py
```

Hace falta ffmpeg con libx265 en el PATH (p. ej. `winget install Gyan.FFmpeg`).
Pruebas sin placa: `.venv\Scripts\python studio\test_studio_core.py` y `studio\test_gui.py`.
Crear el paquete: `powershell -ExecutionPolicy Bypass -File build_exe.ps1`.

## Archivos

- `tools/studio/` — la aplicación (`pdx_studio.py` interfaz, `studio_core.py` lógica, pruebas);
- `tools/make_es.py`, `make_bg.py`, `make_symbols.py`, `tools/dvbs2/` — copiados sin cambios del repositorio de la
  baliza (codificador de la carta, formato de imagen, tablas de tasas DVB-S2).

## Licencia

GPL-3.0 (ver `LICENSE`). Componentes de terceros del paquete: [THIRD_PARTY.md](THIRD_PARTY.md).
Contacto: iz7pdx@gmail.com
