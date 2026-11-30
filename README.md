# PDX Beacon Studio

*English · [Italiano](README_it.md) · [Deutsch](README_de.md) · [Français](README_fr.md) · [Español](README_es.md) ·
[Português](README_pt.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Čeština](README_cs.md) ·
[Русский](README_ru.md) · [日本語](README_ja.md) · [中文](README_zh.md)*

**Pre-release 0.1.1** · Windows app for the [ESP32-S3-CAM_PDX DATV Beacon](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon)
· by IZ7PDX · GPL-3.0

Turn any video or picture into a monoscope `.bin` for the beacon and upload it to the board over Wi-Fi or USB,
without the command line.

> The user interface is in **Italian** for now: the Italian labels are quoted below in *italics*. This is a
> pre-release: please report problems in the Issues.

## Download and run

1. Download `PDX_Beacon_Studio_v0.1.1-pre_Windows.zip` from the [Releases](../../releases).
2. Unzip it anywhere and run `PDX_Beacon_Studio.exe`. ffmpeg is included: nothing else to install.

Windows may warn that the app is from an unknown publisher (it is not code-signed): *More info → Run anyway*.

## 1. Create a beacon `.bin` (tab *Monoscopio .bin*)

**Start.** With no source the app makes the standard monoscope (colour bars). The right-hand panel holds all
the settings; the *Stima* (estimate) bar shows the size against the 3 MB of the custom area.

![Empty monoscope tab](docs/img/step1_start.jpg)

**Load a video or a picture.** Drag it onto the black area or use *Apri file…* (MP4, MOV, MKV, AVI, JPG, PNG…).
The preview shows the frame as it will go on air. With the *Inizio* slider choose where the loop starts; *Durata
del loop* sets the loop length (19.2 s × 1–5); *Inquadratura 16:9* fills the frame by cropping (*Riempi*) or keeps
the whole picture with black bars (*Intero*).

![Video loaded](docs/img/step2_video.jpg)

**Transmission.** *SR minimo* and *FEC più robusto* are the lowest symbol rate and the most robust FEC you will
transmit with: the video bitrate is computed from them, so the monoscope plays correctly at every setting at or
above them. The estimate changes at once (here 500 kS, FEC 1/2 → video 354 kbit/s).

![Symbol rate and FEC](docs/img/step3_sr_fec.jpg)

**Audio.** *Sorgente*: the beacon's 1 kHz tone, the video's own audio (*Audio del video*) or an audio file
(*File audio…*); *Qualità* 32–64 kbit/s.

![Audio source](docs/img/step4_audio.jpg)

**Text.** *QRZ e frequenza nell'immagine* writes the callsign and the frequency on the picture; *Fascia in basso*
adds a band with the frame counter (useful to see lost frames on the receiver).

![Callsign, frequency and frame counter](docs/img/step5_texts.jpg)

**Create.** Press *Crea monoscopio .bin*. When it is done the green line confirms the file (here H.265, loop
19.2 s, 480 frames, 0.92 MB: it fits in the 3 MB). *Anteprima* rebuilds the `.bin` into an MP4, exactly what the
beacon will transmit; *Carica sul beacon →* takes you to the upload tab with the file already chosen.

![Monoscope created](docs/img/step6_done.jpg)

## 2. Upload it to the beacon (tab *Carica sul beacon*)

The beacon must **not be transmitting**. Choose how the PC talks to the board:

- **Wi-Fi (dashboard):** join the PC to the beacon's access point `<CALL>-BEACON` (active only when the TX is
  stopped); the address is `192.168.4.1`. This is the faster way. Factory password: `beacon13cm` (it can be changed in the dashboard).

![Wi-Fi upload](docs/img/upload1_wifi.jpg)

- **USB (COM port):** connect the cable to the board's TTL port (CH340), press *Aggiorna porte* and choose the
  port (here `COM5 USB-SERIAL CH340`). USB is slow: about 5 KB/s, ~6 minutes for 2 MB.

![USB upload on COM5](docs/img/upload2_usb_com.jpg)

Then:

1. **Read the board first:** *Leggi lo stato della scheda* lists what is on it (*Sulla scheda*): standard
   monoscope, custom video, standard PiP background, custom picture.
2. Check the file in *File da caricare* (or choose it with *Sfoglia…*) and press **Carica sul beacon**. Before
   replacing or erasing anything the app reads the board again and **names the file that will be lost**.
3. In the beacon's dashboard set *Monoscopio da trasmettere* = *video personalizzato* (or *immagine
   personalizzata*), then **Applica e salva**.

*Cancella video personalizzato* / *Cancella immagine personalizzata* erase the custom files; the standard
monoscope and the standard PiP background are protected.

![Board status read over USB](docs/img/upload3_board_status.jpg)

## The microSD slot

![Back of the board with the microSD slot](docs/img/board_back_microsd.jpg)

The back of the board has a microSD slot. **The beacon firmware does not use it yet**: the monoscopes live in the
board's internal flash, with room for one custom video (up to 3 MB) and one custom picture, so each upload replaces
the previous one. Keeping several videos on the microSD and choosing a playlist to transmit in rotation from the
dashboard is being studied for a future firmware.

## Run from source

```
cd tools
python -m venv .venv
.venv\Scripts\python -m pip install -r ..\requirements.txt
.venv\Scripts\python studio\pdx_studio.py
```

ffmpeg with libx265 is needed on the PATH (e.g. `winget install Gyan.FFmpeg`).
Tests without a board: `.venv\Scripts\python studio\test_studio_core.py` and `studio\test_gui.py`.
Build the package: `powershell -ExecutionPolicy Bypass -File build_exe.ps1`.

## Files

- `tools/studio/` — the app (`pdx_studio.py` interface, `studio_core.py` logic, tests);
- `tools/make_es.py`, `make_bg.py`, `make_symbols.py`, `tools/dvbs2/` — copied unchanged from the beacon
  repository (monoscope encoder, picture format, DVB-S2 rate tables).

## Licence

GPL-3.0 (see `LICENSE`). Third-party components in the package: see [THIRD_PARTY.md](THIRD_PARTY.md).
Contact: iz7pdx@gmail.com
