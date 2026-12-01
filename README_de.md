# PDX Beacon Studio

*[English](README.md) · [Italiano](README_it.md) · Deutsch · [Français](README_fr.md) · [Español](README_es.md) ·
[Português](README_pt.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Čeština](README_cs.md) ·
[Русский](README_ru.md) · [日本語](README_ja.md) · [中文](README_zh.md)*

**Version 0.2.0** · Programm für Windows und Linux für den [ESP32-S3-CAM_PDX DATV Beacon](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon)
· von IZ7PDX · GPL-3.0

Macht aus jedem Video oder Bild ein Testbild `.bin` für die Bake und lädt es über WLAN oder USB auf die Platine,
ohne Kommandozeile.

> Die Oberfläche gibt es in **12 Sprachen** (Menü oben rechts; beim ersten Start die Sprache des Systems). Die Bildschirmfotos unten zeigen die italienische Oberfläche: die italienischen Beschriftungen stehen *kursiv*.

## Neu in 0.2.0

- **Hochladen auf die microSD über WLAN** (empfohlen): mehrere Testbilder auf der Platine, im Dashboard in eine Abfolge gebracht. Erfordert die Bakenfirmware [v1.3.0](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon/releases) oder neuer.
- Die `.bin` ist auf den TS-Multiplexer der v1.3.0 abgestimmt (keine Videoaussetzer von ~2 s mehr auf Live-Empfängern), der Name enthält minimale SR und FEC: `NAME_SR_Min_500kS_FEC1-2.bin`.
- Freies Einblendfeld *Frequenza/SR/FEC ecc.* (z. B. `2375.000 MHz SR500 FEC1/2`), Reiter *Telecontrollo* (Subaudio-Töne für die Fernsteuerung der Bake).
- **12 Sprachen** und ein **Linux**-Paket: `PDX_Beacon_Studio_v0.2.0_Linux_x86-64.tar.gz` (entpacken, `PDX_Beacon_Studio/PDX_Beacon_Studio` starten; Qt braucht auf manchen Distributionen `libxcb-cursor0`).
- Die Bake auf Firmware **v1.3.0** aktualisieren: mit älterer Firmware kann ein Testbild nahe an der TS-Kapazität auf Live-Empfängern stocken; dort über *Wi-Fi, memoria della scheda* oder USB hochladen.
- 📄 PDF: [English](docs/PDX_Beacon_Studio_0.2.0_news.pdf) · [Italiano](docs/PDX_Beacon_Studio_0.2.0_novita.pdf)

## Herunterladen und starten

1. `PDX_Beacon_Studio_v0.2.0_Windows.zip` unter [Releases](../../releases) herunterladen.
2. An beliebiger Stelle entpacken und `PDX_Beacon_Studio.exe` starten. ffmpeg ist enthalten: sonst nichts zu
   installieren.

Windows kann vor einem unbekannten Herausgeber warnen (das Programm ist nicht signiert): *Weitere Informationen →
Trotzdem ausführen*.

## 1. Ein `.bin` für die Bake erstellen (Reiter *Monoscopio .bin*)

**Start.** Ohne Quelle erzeugt das Programm das Standard-Testbild (Farbbalken). Rechts stehen alle Einstellungen;
der Balken *Stima* (Schätzung) zeigt die Größe im Verhältnis zu den 3 MB des eigenen Speicherbereichs.

![Leerer Testbild-Reiter](docs/img/step1_start.jpg)

**Video oder Bild laden.** Auf die schwarze Fläche ziehen oder *Apri file…* verwenden (MP4, MOV, MKV, AVI, JPG,
PNG…). Die Vorschau zeigt das Bild so, wie es gesendet wird. Mit dem Schieber *Inizio* wählt man den Beginn der
Schleife; *Durata del loop* legt ihre Länge fest (19,2 s × 1–5); *Inquadratura 16:9* füllt das Bild durch
Beschneiden (*Riempi*) oder zeigt es ganz mit schwarzen Rändern (*Intero*).

![Video geladen](docs/img/step2_video.jpg)

**Ton.** *Sorgente* (Quelle): 1-kHz-Ton der Bake, Ton des Videos (*Audio del video*) oder eine Audiodatei
(*File audio…*); *Qualità* 32–64 kbit/s.

![Tonquelle](docs/img/step4_audio.jpg)

**Sendeparameter.** *SR minimo* und *FEC più robusto* sind die niedrigste Symbolrate und der robusteste FEC, mit
denen gesendet wird: daraus wird die Videobitrate berechnet, so läuft das Testbild bei allen gleichen oder höheren
Einstellungen. Die Schätzung ändert sich sofort (hier 500 kS, FEC 1/2 → Video 354 kbit/s).

![Symbolrate und FEC](docs/img/step3_sr_fec.jpg)

**Schrift.** *QRZ e frequenza nell'immagine* schreibt Rufzeichen und Frequenz ins Bild; *Fascia in basso* fügt
einen Streifen mit Bildzähler hinzu (zeigt verlorene Bilder am Empfänger).

![Rufzeichen, Frequenz und Bildzähler](docs/img/step5_texts.jpg)

**Erstellen.** *Crea monoscopio .bin* drücken. Danach bestätigt die grüne Zeile die Datei (hier H.265, Schleife
19,2 s, 480 Bilder, 0,92 MB: passt in die 3 MB). *Anteprima* baut das `.bin` in ein MP4 zurück, genau das, was die
Bake senden wird; *Carica sul beacon →* öffnet den Upload-Reiter mit der bereits gewählten Datei.

![Testbild erstellt](docs/img/step6_done.jpg)

## 2. Auf die Bake laden (Reiter *Carica sul beacon*)

Die Bake darf **nicht senden**. Wählen, wie der PC mit der Platine spricht:

- **WLAN (Dashboard):** den PC mit dem Zugangspunkt der Bake `<RUFZEICHEN>-BEACON` verbinden (nur bei gestoppter
  Sendung aktiv); Adresse `192.168.4.1`. Das ist der schnellere Weg. Werkspasswort: `beacon13cm` (im Dashboard änderbar).

**Bake im Heimnetz (Firmware v1.3.0):** die Adresse vergibt der DHCP des Routers. So finden Sie sie: **1)** in der Liste der verbundenen Geräte des Routers nach dem Namen `<rufzeichen>-beacon` suchen — z. B. `iz7pdx-b-beacon` für IZ7PDX/B (viele Router antworten auch unter `http://iz7pdx-b-beacon`); **2)** im seriellen Protokoll beim Start: `WEB rete fissa "…": pagina su http://192.168.x.y`; **3)** im Dashboard, Reiter *NETZ / SLOTS*, Zeile *Jetzt*. Diese Adresse ins Feld des Studios eintragen (statt `192.168.4.1`). Tipp: im Router reservieren (DHCP-Reservierung), dann ändert sie sich nie.

![Upload über WLAN](docs/img/upload1_wifi.jpg)

- **USB (COM-Port):** das Kabel an den TTL-Port (CH340) der Platine anschließen, *Aggiorna porte* drücken und den
  Port wählen (hier `COM5 USB-SERIAL CH340`). USB ist langsam: etwa 5 KB/s, ~6 Minuten für 2 MB.

![Upload über USB an COM5](docs/img/upload2_usb_com.jpg)

Dann:

1. **Zuerst die Platine lesen:** *Leggi lo stato della scheda* listet den Inhalt (*Sulla scheda*):
   Standard-Testbild, eigenes Video, Standard-PiP-Hintergrund, eigenes Bild.
2. Die Datei unter *File da caricare* prüfen (oder mit *Sfoglia…* wählen) und **Carica sul beacon** drücken. Vor
   dem Ersetzen oder Löschen liest das Programm die Platine erneut und **nennt die Datei, die verloren geht**.
3. Im Dashboard der Bake *Monoscopio da trasmettere* = *video personalizzato* (oder *immagine personalizzata*)
   setzen, dann **Applica e salva**.

*Cancella video personalizzato* / *Cancella immagine personalizzata* löschen die eigenen Dateien; Standard-Testbild
und Standard-PiP-Hintergrund sind geschützt.

![Inhalt der Platine über USB gelesen](docs/img/upload3_board_status.jpg)

## Der microSD-Steckplatz

![Rückseite der Platine mit microSD-Steckplatz](docs/img/board_back_microsd.jpg)

**Ab Firmware v1.3.0 nutzt die Bake die microSD** (FAT32, Ordner `beacon`): bis zu 8 Testbilder mit je bis zu 4 MB, rotierend gesendet, eines pro Zyklus. Hochladen mit *microSD via Wi-Fi (consigliato)* im Reiter *Carica sul beacon* oder mit einem Kartenleser kopieren; im Dashboard anhaken und die Reihenfolge festlegen (*Monoscopio da trasmettere* = microSD-Abfolge). Der interne Flash fasst weiterhin ein eigenes Video (3 MB) und ein eigenes Bild.

**Uploads über WLAN sind sehr schnell** — über den Hotspot der Bake ebenso wie über das Heimnetz: gemessen etwa **570 KB/s**, ein Testbild von 2 MB in **unter 4 Sekunden** (über USB dauert dieselbe Datei etwa 6 Minuten).

![microSD-Karte für die Bake](docs/img/microsd_card.jpg)

## Aus den Quellen starten

```
cd tools
python -m venv .venv
.venv\Scripts\python -m pip install -r ..\requirements.txt
.venv\Scripts\python studio\pdx_studio.py
```

ffmpeg mit libx265 muss im PATH sein (z. B. `winget install Gyan.FFmpeg`).
Tests ohne Platine: `.venv\Scripts\python studio\test_studio_core.py` und `studio\test_gui.py`.
Paket bauen: `powershell -ExecutionPolicy Bypass -File build_exe.ps1`.

## Dateien

- `tools/studio/` — das Programm (`pdx_studio.py` Oberfläche, `studio_core.py` Logik, Tests);
- `tools/make_es.py`, `make_bg.py`, `make_symbols.py`, `tools/dvbs2/` — unverändert aus dem Repository der Bake
  übernommen (Testbild-Encoder, Bildformat, DVB-S2-Ratentabellen).

## Lizenz

GPL-3.0 (siehe `LICENSE`). Fremdkomponenten im Paket: [THIRD_PARTY.md](THIRD_PARTY.md).
Kontakt: iz7pdx@gmail.com
