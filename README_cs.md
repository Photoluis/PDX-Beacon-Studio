# PDX Beacon Studio

*[English](README.md) · [Italiano](README_it.md) · [Deutsch](README_de.md) · [Français](README_fr.md) ·
[Español](README_es.md) · [Português](README_pt.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · Čeština ·
[Русский](README_ru.md) · [日本語](README_ja.md) · [中文](README_zh.md)*

**Verze 0.2.0** · Program pro Windows a Linux k [ESP32-S3-CAM_PDX DATV Beacon](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon)
· autor IZ7PDX · GPL-3.0

Udělá z jakéhokoli videa nebo obrázku monoskop `.bin` pro maják a nahraje ho na desku přes Wi-Fi nebo USB, bez
příkazového řádku.

> Rozhraní je k dispozici ve **12 jazycích** (nabídka vpravo nahoře; poprvé podle jazyka systému). Snímky níže ukazují italské rozhraní: italské popisky jsou uvedeny *kurzívou*.

## Novinky ve verzi 0.2.0

- **Nahrávání na microSD přes Wi-Fi** (doporučeno): více monoskopů na desce, seřazených v seznamu na ovládacím panelu. Vyžaduje firmware majáku [v1.3.0](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon/releases) nebo novější.
- Soubor `.bin` je dimenzován pro multiplexer TS ve v1.3.0 (žádné ~2s výpadky obrazu v živých přijímačích) a jeho název nese minimální SR a FEC: `NAZEV_SR_Min_500kS_FEC1-2.bin`.
- Volné pole titulku *Frequenza/SR/FEC ecc.* (např. `2375.000 MHz SR500 FEC1/2`), karta *Telecontrollo* (podzvukové tóny pro dálkové ovládání majáku).
- **12 jazyků** a balíček pro **Linux**: `PDX_Beacon_Studio_v0.2.0_Linux_x86-64.tar.gz` (rozbalit a spustit `PDX_Beacon_Studio/PDX_Beacon_Studio`; na některých distribucích Qt vyžaduje `libxcb-cursor0`).
- Aktualizujte maják na firmware **v1.3.0**: se starším firmwarem může monoskop blízko kapacity TS v živých přijímačích zamrzat; tam nahrávejte přes *Wi-Fi, memoria della scheda* nebo USB.
- 📄 PDF: [English](docs/PDX_Beacon_Studio_0.2.0_news.pdf) · [Italiano](docs/PDX_Beacon_Studio_0.2.0_novita.pdf)

## Stažení a spuštění

1. Stáhněte `PDX_Beacon_Studio_v0.2.0_Windows.zip` z [Releases](../../releases).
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

**Zvuk.** *Sorgente* (zdroj): tón 1 kHz majáku, zvuk videa (*Audio del video*) nebo zvukový soubor (*File
audio…*); *Qualità* 32–64 kbit/s.

![Zdroj zvuku](docs/img/step4_audio.jpg)

**Vysílání.** *SR minimo* a *FEC più robusto* jsou nejnižší symbolová rychlost a nejodolnější FEC, se kterými budete
vysílat: z nich se počítá datový tok videa, takže monoskop funguje při všech stejných nebo vyšších nastaveních.
Odhad se změní ihned (zde 500 kS, FEC 1/2 → video 354 kbit/s).

![Symbolová rychlost a FEC](docs/img/step3_sr_fec.jpg)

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

**Maják v domácí síti (firmware v1.3.0):** adresu přidělí DHCP routeru. Jak ji najít: **1)** v seznamu připojených zařízení routeru hledejte název `<značka>-beacon` — např. `iz7pdx-b-beacon` pro IZ7PDX/B (mnoho routerů odpovídá i na `http://iz7pdx-b-beacon`); **2)** v sériovém výpisu při startu: `WEB rete fissa "…": pagina su http://192.168.x.y`; **3)** na ovládacím panelu, karta *SÍŤ / SLOTY*, řádek *Teď*. Tuto adresu zadejte do pole Studia (místo `192.168.4.1`). Tip: rezervujte ji v routeru (rezervace DHCP), pak se už nezmění.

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

**Od firmwaru v1.3.0 maják používá microSD** (FAT32, složka `beacon`): až 8 monoskopů po nejvýše 4 MB, vysílaných postupně, jeden za cyklus. Nahrávají se volbou *microSD via Wi-Fi (consigliato)* na kartě *Carica sul beacon* nebo se kopírují čtečkou karet; na ovládacím panelu se zaškrtnou a nastaví se pořadí (*Monoscopio da trasmettere* = seznam microSD). Vnitřní flash dál uchová jedno vlastní video (3 MB) a jeden obrázek.

**Přenos přes Wi-Fi je velmi rychlý** — přes hotspot majáku i přes domácí síť: naměřeno asi **570 KB/s**, monoskop o velikosti 2 MB za **méně než 4 sekundy** (přes USB trvá stejný soubor asi 6 minut).

![Karta microSD pro maják](docs/img/microsd_card.jpg)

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
