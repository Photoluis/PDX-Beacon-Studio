# PDX Beacon Studio

*[English](README.md) · [Italiano](README_it.md) · [Deutsch](README_de.md) · [Français](README_fr.md) ·
[Español](README_es.md) · [Português](README_pt.md) · [Nederlands](README_nl.md) · Polski · [Čeština](README_cs.md) ·
[Русский](README_ru.md) · [日本語](README_ja.md) · [中文](README_zh.md)*

**Wersja 0.2.0** · Program dla Windows i Linux do [ESP32-S3-CAM_PDX DATV Beacon](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon)
· autor IZ7PDX · GPL-3.0

Zamienia dowolny film lub obraz w planszę testową `.bin` dla radiolatarni i wgrywa ją na płytkę przez Wi-Fi lub
USB, bez wiersza poleceń.

> Interfejs jest dostępny w **12 językach** (menu w prawym górnym rogu; za pierwszym razem język systemu). Zrzuty ekranu niżej pokazują interfejs włoski: włoskie napisy podano *kursywą*.

## Nowości w 0.2.0

- **Wgrywanie na microSD przez Wi-Fi** (zalecane): wiele plansz na płytce, ułożonych w listę w panelu. Wymaga firmware radiolatarni [v1.3.0](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon/releases) lub nowszego.
- Plik `.bin` jest dopasowany do multipleksera TS z v1.3.0 (koniec ~2-sekundowych zatrzymań obrazu w odbiornikach na żywo), a nazwa zawiera minimalne SR i FEC: `NAZWA_SR_Min_500kS_FEC1-2.bin`.
- Wolne pole napisu *Frequenza/SR/FEC ecc.* (np. `2375.000 MHz SR500 FEC1/2`), karta *Telecontrollo* (tony podakustyczne do zdalnego sterowania radiolatarnią).
- **12 języków** i pakiet dla **Linux**: `PDX_Beacon_Studio_v0.2.0_Linux_x86-64.tar.gz` (rozpakować i uruchomić `PDX_Beacon_Studio/PDX_Beacon_Studio`; w niektórych dystrybucjach Qt wymaga `libxcb-cursor0`).
- Zaktualizuj radiolatarnię do firmware **v1.3.0**: przy starszym firmware plansza bliska pojemności TS może się zatrzymywać w odbiornikach na żywo; tam wgrywaj przez *Wi-Fi, memoria della scheda* lub USB.
- 📄 PDF: [English](docs/PDX_Beacon_Studio_0.2.0_news.pdf) · [Italiano](docs/PDX_Beacon_Studio_0.2.0_novita.pdf)

## Pobranie i uruchomienie

1. Pobierz `PDX_Beacon_Studio_v0.2.0_Windows.zip` z [Releases](../../releases).
2. Rozpakuj w dowolnym miejscu i uruchom `PDX_Beacon_Studio.exe`. ffmpeg jest w zestawie: nic więcej nie trzeba
   instalować.

Windows może ostrzec o nieznanym wydawcy (program nie jest podpisany): *Więcej informacji → Uruchom mimo to*.

## 1. Tworzenie pliku `.bin` radiolatarni (karta *Monoscopio .bin*)

**Start.** Bez źródła program tworzy standardową planszę (pasy kolorów). Prawy panel zawiera wszystkie ustawienia;
pasek *Stima* (szacunek) pokazuje rozmiar względem 3 MB obszaru użytkownika.

![Pusta karta planszy](docs/img/step1_start.jpg)

**Wczytanie filmu lub obrazu.** Przeciągnij go na czarne pole albo użyj *Apri file…* (MP4, MOV, MKV, AVI, JPG,
PNG…). Podgląd pokazuje klatkę tak, jak pójdzie w eter. Suwakiem *Inizio* wybiera się początek pętli; *Durata del
loop* ustala jej długość (19,2 s × 1–5); *Inquadratura 16:9* wypełnia kadr przez przycięcie (*Riempi*) lub pokazuje
cały obraz z czarnymi pasami (*Intero*).

![Wczytany film](docs/img/step2_video.jpg)

**Dźwięk.** *Sorgente* (źródło): ton 1 kHz radiolatarni, dźwięk filmu (*Audio del video*) lub plik dźwiękowy
(*File audio…*); *Qualità* 32–64 kbit/s.

![Źródło dźwięku](docs/img/step4_audio.jpg)

**Nadawanie.** *SR minimo* i *FEC più robusto* to najniższa szybkość symbolowa i najbardziej odporny FEC, z jakimi
będziesz nadawać: z nich liczona jest przepływność wideo, więc plansza działa przy wszystkich ustawieniach równych
lub wyższych. Szacunek zmienia się od razu (tu 500 kS, FEC 1/2 → wideo 354 kbit/s).

![Szybkość symbolowa i FEC](docs/img/step3_sr_fec.jpg)

**Napisy.** *QRZ e frequenza nell'immagine* umieszcza znak wywoławczy i częstotliwość na obrazie; *Fascia in basso*
dodaje pasek z licznikiem klatek (przydatny do wykrywania zgubionych klatek po stronie odbiornika).

![Znak, częstotliwość i licznik klatek](docs/img/step5_texts.jpg)

**Tworzenie.** Naciśnij *Crea monoscopio .bin*. Na koniec zielona linia potwierdza plik (tu H.265, pętla 19,2 s,
480 klatek, 0,92 MB: mieści się w 3 MB). *Anteprima* odtwarza `.bin` jako MP4, dokładnie to, co nada
radiolatarnia; *Carica sul beacon →* przechodzi do karty wgrywania z już wybranym plikiem.

![Plansza utworzona](docs/img/step6_done.jpg)

## 2. Wgrywanie do radiolatarni (karta *Carica sul beacon*)

Radiolatarnia **nie może nadawać**. Wybierz sposób połączenia komputera z płytką:

- **Wi-Fi (panel):** połącz komputer z punktem dostępowym radiolatarni `<ZNAK>-BEACON` (aktywny tylko przy
  zatrzymanym nadawaniu); adres to `192.168.4.1`. To szybsza droga. Hasło fabryczne: `beacon13cm` (można je zmienić w panelu).

**Radiolatarnia w sieci domowej (firmware v1.3.0):** adres nadaje serwer DHCP routera. Jak go znaleźć: **1)** na liście podłączonych urządzeń routera szukaj nazwy `<znak>-beacon` — np. `iz7pdx-b-beacon` dla IZ7PDX/B (wiele routerów odpowiada też pod `http://iz7pdx-b-beacon`); **2)** w dzienniku szeregowym przy starcie: `WEB rete fissa "…": pagina su http://192.168.x.y`; **3)** w panelu, karta *SIEĆ / SLOTY*, wiersz *Teraz*. Wpisz ten adres w pole Studio (zamiast `192.168.4.1`). Rada: zarezerwuj go w routerze (rezerwacja DHCP), wtedy się nie zmieni.

![Wgrywanie przez Wi-Fi](docs/img/upload1_wifi.jpg)

- **USB (port COM):** podłącz kabel do portu TTL (CH340) płytki, naciśnij *Aggiorna porte* i wybierz port (tu
  `COM5 USB-SERIAL CH340`). USB jest wolne: około 5 KB/s, ~6 minut na 2 MB.

![Wgrywanie przez USB na COM5](docs/img/upload2_usb_com.jpg)

Następnie:

1. **Najpierw odczytaj płytkę:** *Leggi lo stato della scheda* pokazuje zawartość (*Sulla scheda*): plansza
   standardowa, film użytkownika, standardowe tło PiP, obraz użytkownika.
2. Sprawdź plik w *File da caricare* (lub wybierz go przez *Sfoglia…*) i naciśnij **Carica sul beacon**. Przed
   zastąpieniem lub skasowaniem program ponownie odczytuje płytkę i **podaje nazwę pliku, który zostanie utracony**.
3. W panelu radiolatarni ustaw *Monoscopio da trasmettere* = *video personalizzato* (lub *immagine
   personalizzata*), a potem **Applica e salva**.

*Cancella video personalizzato* / *Cancella immagine personalizzata* kasują pliki użytkownika; plansza standardowa
i standardowe tło PiP są chronione.

![Stan płytki odczytany przez USB](docs/img/upload3_board_status.jpg)

## Gniazdo microSD

![Spód płytki z gniazdem microSD](docs/img/board_back_microsd.jpg)

**Od firmware v1.3.0 radiolatarnia używa karty microSD** (FAT32, folder `beacon`): do 8 plansz po maks. 4 MB, nadawanych po kolei, po jednej na cykl. Wgrywa się je opcją *microSD via Wi-Fi (consigliato)* w karcie *Carica sul beacon* albo kopiuje czytnikiem kart; w panelu zaznacza się je i ustala kolejność (*Monoscopio da trasmettere* = lista microSD). Wewnętrzna pamięć flash nadal mieści jeden własny film (3 MB) i jeden obraz.

**Przesyłanie przez Wi-Fi jest bardzo szybkie** — zarówno przez hotspot radiolatarni, jak i przez sieć domową: zmierzone ok. **570 KB/s**, plansza 2 MB w **mniej niż 4 sekundy** (przez USB ten sam plik trwa ok. 6 minut).

![Karta microSD dla radiolatarni](docs/img/microsd_card.jpg)

## Uruchomienie ze źródeł

```
cd tools
python -m venv .venv
.venv\Scripts\python -m pip install -r ..\requirements.txt
.venv\Scripts\python studio\pdx_studio.py
```

Potrzebny jest ffmpeg z libx265 w PATH (np. `winget install Gyan.FFmpeg`).
Testy bez płytki: `.venv\Scripts\python studio\test_studio_core.py` i `studio\test_gui.py`.
Budowa pakietu: `powershell -ExecutionPolicy Bypass -File build_exe.ps1`.

## Pliki

- `tools/studio/` — program (`pdx_studio.py` interfejs, `studio_core.py` logika, testy);
- `tools/make_es.py`, `make_bg.py`, `make_symbols.py`, `tools/dvbs2/` — skopiowane bez zmian z repozytorium
  radiolatarni (koder planszy, format obrazu, tabele przepływności DVB-S2).

## Licencja

GPL-3.0 (zob. `LICENSE`). Składniki zewnętrzne w pakiecie: [THIRD_PARTY.md](THIRD_PARTY.md).
Kontakt: iz7pdx@gmail.com
