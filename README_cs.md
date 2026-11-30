# PDX Beacon Studio

*[English](README.md) · [Italiano](README_it.md) · [Deutsch](README_de.md) · [Français](README_fr.md) ·
[Español](README_es.md) · [Português](README_pt.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · Čeština ·
[Русский](README_ru.md) · [日本語](README_ja.md) · [中文](README_zh.md)*

**Předběžná verze 0.1.1** · Program pro Windows k [ESP32-S3-CAM_PDX DATV Beacon](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon)
· autor IZ7PDX · GPL-3.0

Udělá z jakéhokoli videa nebo obrázku monoskop `.bin` pro maják a nahraje ho na desku přes Wi-Fi nebo USB, bez
příkazového řádku.

> Rozhraní je zatím **italsky**: italské popisky jsou níže uvedeny *kurzívou*. Jde o předběžnou verzi: problémy
> prosím hlaste v Issues.

## Stažení a spuštění

1. Stáhněte `PDX_Beacon_Studio_v0.1.1-pre_Windows.zip` z [Releases](../../releases).
2. Rozbalte kamkoli a spusťte `PDX_Beacon_Studio.exe`. ffmpeg je přiložen: nic dalšího se neinstaluje.

Windows může varovat před neznámým vydavatelem (program není podepsán): *Další informace → Přesto spustit*.

## 1. Vytvoření `.bin` pro maják (karta *Monoscopio .bin*)

**Začátek.** Bez zdroje program vytvoří standardní monoskop (barevné pruhy). Pravý panel obsahuje všechna
nastavení; pruh *Stima* (odhad) ukazuje velikost vůči 3 MB uživatelské oblasti.

![Prázdná karta monoskopu](docs/img/step1_start.jpg)

**Načtení videa nebo obrázku.** Přetáhněte ho na černou plochu nebo použijte *Apri file…* (MP4, MOV, MKV, AVI,
JPG, PNG…). Náhled ukazuje snímek tak, jak půjde do éteru. Posuvníkem *Inizio* zvolíte začátek smyčky; *Durata del
loop* určuje její délku (19,2 s × 1–5); *Inquadratura 16:9* vyplní obraz ořezem (*Riempi*) nebo ponechá celý obraz
s černými pruhy (*Intero*).

![Načtené video](docs/img/step2_video.jpg)

**Vysílání.** *SR minimo* a *FEC più robusto* jsou nejnižší symbolová rychlost a nejodolnější FEC, se kterými budete
vysílat: z nich se počítá datový tok videa, takže monoskop funguje při všech stejných nebo vyšších nastaveních.
Odhad se změní ihned (zde 500 kS, FEC 1/2 → video 354 kbit/s).

![Symbolová rychlost a FEC](docs/img/step3_sr_fec.jpg)

**Zvuk.** *Sorgente* (zdroj): tón 1 kHz majáku, zvuk videa (*Audio del video*) nebo zvukový soubor (*File
audio…*); *Qualità* 32–64 kbit/s.

![Zdroj zvuku](docs/img/step4_audio.jpg)

**Texty.** *QRZ e frequenza nell'immagine* vepíše značku a kmitočet do obrazu; *Fascia in basso* přidá pruh s
počítadlem snímků (užitečné pro ztracené snímky na straně přijímače).

![Značka, kmitočet a počítadlo snímků](docs/img/step5_texts.jpg)

**Vytvoření.** Stiskněte *Crea monoscopio .bin*. Na konci zelený řádek potvrdí soubor (zde H.265, smyčka 19,2 s,
480 snímků, 0,92 MB: vejde se do 3 MB). *Anteprima* převede `.bin` zpět do MP4, přesně to, co bude maják vysílat;
*Carica sul beacon →* otevře kartu nahrávání s již zvoleným souborem.

![Monoskop vytvořen](docs/img/step6_done.jpg)

## 2. Nahrání do majáku (karta *Carica sul beacon*)

Maják **nesmí vysílat**. Zvolte, jak počítač komunikuje s deskou:

- **Wi-Fi (panel):** připojte počítač k přístupovému bodu majáku `<ZNAČKA>-BEACON` (aktivní jen při zastaveném
  vysílání); adresa je `192.168.4.1`. To je rychlejší cesta. Tovární heslo: `beacon13cm` (lze změnit v panelu).

![Nahrání přes Wi-Fi](docs/img/upload1_wifi.jpg)

- **USB (port COM):** připojte kabel k portu TTL (CH340) desky, stiskněte *Aggiorna porte* a zvolte port (zde
  `COM5 USB-SERIAL CH340`). USB je pomalé: asi 5 KB/s, ~6 minut na 2 MB.

![Nahrání přes USB na COM5](docs/img/upload2_usb_com.jpg)

Potom:

1. **Nejdříve přečtěte desku:** *Leggi lo stato della scheda* vypíše obsah (*Sulla scheda*): standardní monoskop,
   vlastní video, standardní pozadí PiP, vlastní obrázek.
2. Zkontrolujte soubor v *File da caricare* (nebo ho zvolte přes *Sfoglia…*) a stiskněte **Carica sul beacon**.
   Před nahrazením nebo smazáním program desku znovu přečte a **pojmenuje soubor, který bude ztracen**.
3. V panelu majáku nastavte *Monoscopio da trasmettere* = *video personalizzato* (nebo *immagine personalizzata*)
   a pak **Applica e salva**.

*Cancella video personalizzato* / *Cancella immagine personalizzata* smažou vlastní soubory; standardní monoskop a
standardní pozadí PiP jsou chráněné.

![Stav desky přečtený přes USB](docs/img/upload3_board_status.jpg)

## Slot microSD

![Zadní strana desky se slotem microSD](docs/img/board_back_microsd.jpg)

Na zadní straně desky je slot microSD. **Firmware majáku ho zatím nepoužívá**: monoskopy jsou ve vnitřní paměti
flash s místem pro jedno vlastní video (až 3 MB) a jeden vlastní obrázek, takže každé nahrání nahradí předchozí.
Ukládání více videí na microSD a výběr seznamu vysílaného střídavě z panelu se zkoumá pro budoucí firmware.

## Spuštění ze zdrojových kódů

```
cd tools
python -m venv .venv
.venv\Scripts\python -m pip install -r ..\requirements.txt
.venv\Scripts\python studio\pdx_studio.py
```

Je potřeba ffmpeg s libx265 v PATH (např. `winget install Gyan.FFmpeg`).
Testy bez desky: `.venv\Scripts\python studio\test_studio_core.py` a `studio\test_gui.py`.
Sestavení balíčku: `powershell -ExecutionPolicy Bypass -File build_exe.ps1`.

## Soubory

- `tools/studio/` — program (`pdx_studio.py` rozhraní, `studio_core.py` logika, testy);
- `tools/make_es.py`, `make_bg.py`, `make_symbols.py`, `tools/dvbs2/` — převzaty beze změn z repozitáře majáku
  (kodér monoskopu, formát obrázku, tabulky rychlostí DVB-S2).

## Licence

GPL-3.0 (viz `LICENSE`). Komponenty třetích stran v balíčku: [THIRD_PARTY.md](THIRD_PARTY.md).
Kontakt: iz7pdx@gmail.com
