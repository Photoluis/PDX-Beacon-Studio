# PDX Beacon Studio

*[English](README.md) · [Italiano](README_it.md) · [Deutsch](README_de.md) · [Français](README_fr.md) ·
[Español](README_es.md) · [Português](README_pt.md) · Nederlands · [Polski](README_pl.md) · [Čeština](README_cs.md) ·
[Русский](README_ru.md) · [日本語](README_ja.md) · [中文](README_zh.md)*

**Versie 0.2.0** · Programma voor Windows en Linux voor de [ESP32-S3-CAM_PDX DATV Beacon](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon)
· door IZ7PDX · GPL-3.0

Maakt van elke video of afbeelding een testbeeld `.bin` voor het baken en zet het via wifi of USB op de print,
zonder opdrachtregel.

> De bediening is beschikbaar in **12 talen** (menu rechtsboven; de eerste keer de taal van het systeem). De schermafbeeldingen hieronder tonen de Italiaanse bediening: de Italiaanse opschriften staan *cursief*.

## Nieuw in 0.2.0

- **Uploaden naar de microSD via wifi** (aanbevolen): meerdere testbeelden op het bord, in een afspeellijst gezet vanuit het dashboard. Vereist bakenfirmware [v1.3.0](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon/releases) of nieuwer.
- De `.bin` is afgestemd op de TS-multiplexer van v1.3.0 (geen video-onderbrekingen van ~2 s meer op live-ontvangers) en de naam bevat de minimale SR en FEC: `NAAM_SR_Min_500kS_FEC1-2.bin`.
- Vrij tekstveld in beeld *Frequenza/SR/FEC ecc.* (bijv. `2375.000 MHz SR500 FEC1/2`), tabblad *Telecontrollo* (subaudiotonen voor de afstandsbediening van het baken).
- **12 talen** en een **Linux**-pakket: `PDX_Beacon_Studio_v0.2.0_Linux_x86-64.tar.gz` (uitpakken, `PDX_Beacon_Studio/PDX_Beacon_Studio` starten; op sommige distributies vraagt Qt `libxcb-cursor0`).
- Werk het baken bij naar firmware **v1.3.0**: met oudere firmware kan een testbeeld dicht bij de TS-capaciteit haperen op live-ontvangers; upload daar via *Wi-Fi, memoria della scheda* of USB.
- 📄 PDF: [English](docs/PDX_Beacon_Studio_0.2.0_news.pdf) · [Italiano](docs/PDX_Beacon_Studio_0.2.0_novita.pdf)

## Downloaden en starten

1. Download `PDX_Beacon_Studio_v0.2.0_Windows.zip` via [Releases](../../releases).
2. Pak het ergens uit en start `PDX_Beacon_Studio.exe`. ffmpeg zit erbij: verder niets te installeren.

Windows kan waarschuwen voor een onbekende uitgever (het programma is niet ondertekend): *Meer info → Toch
uitvoeren*.

## 1. Een `.bin` voor het baken maken (tabblad *Monoscopio .bin*)

**Begin.** Zonder bron maakt het programma het standaard testbeeld (kleurbalken). Rechts staan alle instellingen;
de balk *Stima* (schatting) toont de grootte ten opzichte van de 3 MB van het eigen geheugengebied.

![Leeg testbeeld-tabblad](docs/img/step1_start.jpg)

**Een video of afbeelding laden.** Sleep die naar het zwarte vlak of gebruik *Apri file…* (MP4, MOV, MKV, AVI,
JPG, PNG…). Het voorbeeld toont het beeld zoals het uitgezonden wordt. Met de schuif *Inizio* kiest u het begin van
de lus; *Durata del loop* bepaalt de lengte (19,2 s × 1–5); *Inquadratura 16:9* vult het beeld door bij te snijden
(*Riempi*) of toont het geheel met zwarte balken (*Intero*).

![Video geladen](docs/img/step2_video.jpg)

**Geluid.** *Sorgente* (bron): de 1 kHz-toon van het baken, het geluid van de video (*Audio del video*) of een
geluidsbestand (*File audio…*); *Qualità* 32–64 kbit/s.

![Geluidsbron](docs/img/step4_audio.jpg)

**Uitzending.** *SR minimo* en *FEC più robusto* zijn de laagste symboolsnelheid en de robuustste FEC waarmee u
uitzendt: daaruit wordt de videobitsnelheid berekend, zodat het testbeeld werkt bij alle gelijke of hogere
instellingen. De schatting verandert meteen (hier 500 kS, FEC 1/2 → video 354 kbit/s).

![Symboolsnelheid en FEC](docs/img/step3_sr_fec.jpg)

**Tekst.** *QRZ e frequenza nell'immagine* zet roepnaam en frequentie in beeld; *Fascia in basso* voegt een strook
met beeldteller toe (handig om verloren beelden bij de ontvanger te zien).

![Roepnaam, frequentie en beeldteller](docs/img/step5_texts.jpg)

**Maken.** Druk op *Crea monoscopio .bin*. Daarna bevestigt de groene regel het bestand (hier H.265, lus 19,2 s,
480 beelden, 0,92 MB: past in de 3 MB). *Anteprima* zet het `.bin` terug om naar MP4, precies wat het baken zal
uitzenden; *Carica sul beacon →* opent het upload-tabblad met het bestand al gekozen.

![Testbeeld gemaakt](docs/img/step6_done.jpg)

## 2. Op het baken zetten (tabblad *Carica sul beacon*)

Het baken mag **niet uitzenden**. Kies hoe de pc met de print praat:

- **Wifi (dashboard):** verbind de pc met het toegangspunt van het baken `<ROEPNAAM>-BEACON` (alleen actief als de
  uitzending stilstaat); het adres is `192.168.4.1`. Dit is de snelste weg. Fabriekswachtwoord: `beacon13cm` (te wijzigen in het dashboard).

**Baken op het thuisnetwerk (firmware v1.3.0):** het adres komt van de DHCP-server van de router. Zo vind je het: **1)** zoek in de lijst met verbonden apparaten van de router naar de naam `<roepnaam>-beacon` — bijv. `iz7pdx-b-beacon` voor IZ7PDX/B (veel routers antwoorden ook op `http://iz7pdx-b-beacon`); **2)** in het seriële logboek bij het opstarten: `WEB rete fissa "…": pagina su http://192.168.x.y`; **3)** in het dashboard, tabblad *NETWERK / SLOTS*, regel *Nu*. Vul dat adres in het veld van de Studio in (in plaats van `192.168.4.1`). Tip: reserveer het in de router (DHCP-reservering), dan verandert het nooit meer.

![Upload via wifi](docs/img/upload1_wifi.jpg)

- **USB (COM-poort):** sluit de kabel aan op de TTL-poort (CH340) van de print, druk op *Aggiorna porte* en kies de
  poort (hier `COM5 USB-SERIAL CH340`). USB is traag: ongeveer 5 KB/s, ~6 minuten voor 2 MB.

![Upload via USB op COM5](docs/img/upload2_usb_com.jpg)

Daarna:

1. **Lees eerst de print:** *Leggi lo stato della scheda* toont de inhoud (*Sulla scheda*): standaard testbeeld,
   eigen video, standaard PiP-achtergrond, eigen afbeelding.
2. Controleer het bestand bij *File da caricare* (of kies het met *Sfoglia…*) en druk op **Carica sul beacon**.
   Voor het vervangen of wissen leest het programma de print opnieuw en **noemt het het bestand dat verloren gaat**.
3. Zet in het dashboard van het baken *Monoscopio da trasmettere* = *video personalizzato* (of *immagine
   personalizzata*) en daarna **Applica e salva**.

*Cancella video personalizzato* / *Cancella immagine personalizzata* wissen de eigen bestanden; het standaard
testbeeld en de standaard PiP-achtergrond zijn beschermd.

![Inhoud van de print via USB gelezen](docs/img/upload3_board_status.jpg)

## De microSD-sleuf

![Achterkant van de print met de microSD-sleuf](docs/img/board_back_microsd.jpg)

**Vanaf firmware v1.3.0 gebruikt het baken de microSD** (FAT32, map `beacon`): tot 8 testbeelden van elk hoogstens 4 MB, beurtelings uitgezonden, één per cyclus. Uploaden met *microSD via Wi-Fi (consigliato)* op het tabblad *Carica sul beacon* of kopiëren met een kaartlezer; in het dashboard aanvinken en de volgorde bepalen (*Monoscopio da trasmettere* = microSD-afspeellijst). Het interne flashgeheugen bewaart nog een eigen video (3 MB) en een eigen afbeelding.

**Uploaden via wifi gaat razendsnel** — via de hotspot van het baken én via het thuisnetwerk: gemeten zo'n **570 KB/s**, een testbeeld van 2 MB in **minder dan 4 seconden** (via USB duurt hetzelfde bestand ongeveer 6 minuten).

![microSD-kaart voor het baken](docs/img/microsd_card.jpg)

## Starten vanuit de broncode

```
cd tools
python -m venv .venv
.venv\Scripts\python -m pip install -r ..\requirements.txt
.venv\Scripts\python studio\pdx_studio.py
```

ffmpeg met libx265 moet in het PATH staan (bijv. `winget install Gyan.FFmpeg`).
Tests zonder print: `.venv\Scripts\python studio\test_studio_core.py` en `studio\test_gui.py`.
Pakket bouwen: `powershell -ExecutionPolicy Bypass -File build_exe.ps1`.

## Bestanden

- `tools/studio/` — het programma (`pdx_studio.py` bediening, `studio_core.py` logica, tests);
- `tools/make_es.py`, `make_bg.py`, `make_symbols.py`, `tools/dvbs2/` — ongewijzigd overgenomen uit de repository
  van het baken (testbeeld-encoder, beeldformaat, DVB-S2-snelheidstabellen).

## Licentie

GPL-3.0 (zie `LICENSE`). Onderdelen van derden in het pakket: [THIRD_PARTY.md](THIRD_PARTY.md).
Contact: iz7pdx@gmail.com
