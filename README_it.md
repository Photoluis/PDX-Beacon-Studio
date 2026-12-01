# PDX Beacon Studio

*[English](README.md) · Italiano · [Deutsch](README_de.md) · [Français](README_fr.md) · [Español](README_es.md) ·
[Português](README_pt.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Čeština](README_cs.md) ·
[Русский](README_ru.md) · [日本語](README_ja.md) · [中文](README_zh.md)*

**Versione 0.2.0** · App per Windows e Linux per l' [ESP32-S3-CAM_PDX DATV Beacon](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon)
· di IZ7PDX · GPL-3.0

Trasforma qualsiasi video o immagine in un monoscopio `.bin` per il beacon e lo carica sulla scheda via Wi-Fi o
USB, senza riga di comando.

> L'interfaccia è disponibile in **12 lingue** (menu in alto a destra; la prima volta segue la lingua del sistema). Le schermate qui sotto mostrano l'interfaccia italiana.

## Novità della 0.2.0

- **Caricamento sulla microSD via Wi-Fi** (consigliato): più monoscopi sulla scheda, messi in scaletta dalla dashboard. Serve il firmware del beacon [v1.3.0](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon/releases) o seguente.
- Il `.bin` è dimensionato sul multiplexer TS della v1.3.0 (niente più blocchi di ~2 s del video sui ricevitori dal vivo) e il nome riporta SR e FEC minimi: `NOME_SR_Min_500kS_FEC1-2.bin`.
- Campo libero in sovrimpressione *Frequenza/SR/FEC ecc.* (es. `2375.000 MHz SR500 FEC1/2`), scheda *Telecontrollo* (toni sub-audio per il telecontrollo del beacon).
- **12 lingue** e pacchetto **Linux**: `PDX_Beacon_Studio_v0.2.0_Linux_x86-64.tar.gz` (estrarre e avviare `PDX_Beacon_Studio/PDX_Beacon_Studio`; su alcune distribuzioni Qt chiede `libxcb-cursor0`).
- Aggiornate il beacon al firmware **v1.3.0**: con i firmware precedenti un monoscopio vicino alla capacità del flusso può bloccarsi sui ricevitori dal vivo; lì usate il caricamento *Wi-Fi, memoria della scheda* o USB.
- 📄 PDF: [English](docs/PDX_Beacon_Studio_0.2.0_news.pdf) · [Italiano](docs/PDX_Beacon_Studio_0.2.0_novita.pdf)

## Scaricare e avviare

1. Scaricare `PDX_Beacon_Studio_v0.2.0_Windows.zip` dalle [Release](../../releases).
2. Scompattarlo dove si vuole e avviare `PDX_Beacon_Studio.exe`. ffmpeg è incluso: non serve installare altro.

Windows può avvisare che l'editore è sconosciuto (l'app non è firmata): *Ulteriori informazioni → Esegui comunque*.

## 1. Creare il `.bin` del beacon (scheda *Monoscopio .bin*)

**Partenza.** Senza sorgente l'app crea il monoscopio standard (barre colorate). Il pannello a destra contiene
tutte le impostazioni; la barra *Stima* mostra la dimensione rispetto ai 3 MB dell'area personalizzata.

![Scheda Monoscopio vuota](docs/img/step1_start.jpg)

**Caricare un video o un'immagine.** Trascinarlo sull'area nera o usare *Apri file…* (MP4, MOV, MKV, AVI, JPG,
PNG…). L'anteprima mostra il fotogramma come andrà in aria. Con il cursore *Inizio* si sceglie dove parte il loop;
*Durata del loop* ne fissa la lunghezza (19,2 s × 1–5); *Inquadratura 16:9* riempie ritagliando (*Riempi*) o
tiene l'immagine intera con bande nere (*Intero*).

![Video caricato](docs/img/step2_video.jpg)

**Audio.** *Sorgente*: tono da 1 kHz del beacon, *Audio del video* oppure *File audio…*; *Qualità* 32–64 kbit/s.

![Sorgente audio](docs/img/step4_audio.jpg)

**Trasmissione.** *SR minimo* e *FEC più robusto* sono il symbol rate più basso e il FEC più robusto con cui si
trasmetterà: da questi si calcola il bitrate del video, così il monoscopio va bene con tutte le impostazioni pari
o superiori. La stima cambia subito (qui 500 kS, FEC 1/2 → video 354 kbit/s).

![Symbol rate e FEC](docs/img/step3_sr_fec.jpg)

**Scritte.** *QRZ e frequenza nell'immagine* scrive nominativo e frequenza sull'immagine; *Fascia in basso*
aggiunge una fascia con il contatore dei fotogrammi (utile per vedere i fotogrammi persi in ricezione).

![QRZ, frequenza e contatore](docs/img/step5_texts.jpg)

**Creare.** Premere *Crea monoscopio .bin*. Alla fine la riga verde conferma il file (qui H.265, loop 19,2 s,
480 immagini, 0,92 MB: entra nei 3 MB). *Anteprima* ricostruisce il `.bin` in MP4, cioè esattamente ciò che il
beacon trasmetterà; *Carica sul beacon →* porta alla scheda del caricamento con il file già scelto.

![Monoscopio creato](docs/img/step6_done.jpg)

## 2. Caricarlo sul beacon (scheda *Carica sul beacon*)

Il beacon **non deve trasmettere**. Scegliere come il PC parla con la scheda:

- **Wi-Fi (dashboard):** collegare il PC all'access point del beacon `<QRZ>-BEACON` (attivo solo a TX ferma);
  l'indirizzo è `192.168.4.1`. È la strada più veloce. Password di fabbrica: `beacon13cm` (si cambia dalla dashboard).

**Beacon sulla rete di casa (firmware v1.3.0):** l'indirizzo lo assegna il DHCP del router. Per trovarlo: **1)** nell'elenco dei dispositivi collegati al router cercate il nome `<nominativo>-beacon` — es. `iz7pdx-b-beacon` per IZ7PDX/B (molti router rispondono anche a `http://iz7pdx-b-beacon`); **2)** sulla seriale all'avvio: `WEB rete fissa "…": pagina su http://192.168.x.y`; **3)** nella dashboard, scheda *RETE / SLOT*, riga *Adesso*. Scrivete quell'indirizzo nel campo dello Studio (al posto di `192.168.4.1`). Consiglio: prenotatelo nel router (prenotazione DHCP), così non cambia più.

![Caricamento via Wi-Fi](docs/img/upload1_wifi.jpg)

- **USB (porta COM):** collegare il cavo alla porta TTL (CH340) della scheda, premere *Aggiorna porte* e scegliere
  la porta (qui `COM5 USB-SERIAL CH340`). La USB è lenta: circa 5 KB/s, ~6 minuti per 2 MB.

![Caricamento via USB su COM5](docs/img/upload2_usb_com.jpg)

Poi:

1. **Prima leggere la scheda:** *Leggi lo stato della scheda* elenca cosa c'è (*Sulla scheda*): monoscopio
   standard, video personalizzato, sfondo PiP standard, immagine personalizzata.
2. Controllare il file in *File da caricare* (o sceglierlo con *Sfoglia…*) e premere **Carica sul beacon**. Prima
   di sostituire o cancellare, l'app rilegge la scheda e **dice il nome del file che andrà perso**.
3. Nella dashboard del beacon impostare *Monoscopio da trasmettere* = *video personalizzato* (o *immagine
   personalizzata*), poi **Applica e salva**.

*Cancella video personalizzato* / *Cancella immagine personalizzata* cancellano i file personalizzati; il
monoscopio standard e lo sfondo standard del PiP sono protetti.

![Stato della scheda letto via USB](docs/img/upload3_board_status.jpg)

## L'alloggiamento della microSD

![Retro della scheda con la microSD](docs/img/board_back_microsd.jpg)

**Dal firmware v1.3.0 il beacon usa la microSD** (FAT32, cartella `beacon`): fino a 8 monoscopi da 4 MB l'uno, trasmessi a rotazione, uno per ciclo. Si caricano con *microSD via Wi-Fi (consigliato)* nella scheda *Carica sul beacon*, oppure si copiano con un lettore di schede; nella dashboard si spuntano e si mette l'ordine (*Monoscopio da trasmettere* = scaletta microSD). La flash interna conserva un video (3 MB) e un'immagine personalizzati.

**I trasferimenti via Wi-Fi sono velocissimi** — sia con l'hotspot del beacon sia con la rete di casa: circa **570 KB/s** misurati, un monoscopio da 2 MB in **meno di 4 secondi** (via USB lo stesso file richiede circa 6 minuti).

![microSD per il beacon](docs/img/microsd_card.jpg)

## Avvio dai sorgenti

```
cd tools
python -m venv .venv
.venv\Scripts\python -m pip install -r ..\requirements.txt
.venv\Scripts\python studio\pdx_studio.py
```

Serve ffmpeg con libx265 nel PATH (es. `winget install Gyan.FFmpeg`).
Prove senza scheda: `.venv\Scripts\python studio\test_studio_core.py` e `studio\test_gui.py`.
Pacchetto: `powershell -ExecutionPolicy Bypass -File build_exe.ps1`.

## File

- `tools/studio/`: l'app (`pdx_studio.py` interfaccia, `studio_core.py` logica, prove);
- `tools/make_es.py`, `make_bg.py`, `make_symbols.py`, `tools/dvbs2/`: copiati invariati dal repository del beacon
  (codifica del monoscopio, formato immagine, tabelle dei bitrate DVB-S2).

## Licenza

GPL-3.0 (vedi `LICENSE`). Componenti di terze parti nel pacchetto: [THIRD_PARTY.md](THIRD_PARTY.md).
Contatto: iz7pdx@gmail.com
