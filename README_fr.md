# PDX Beacon Studio

*[English](README.md) · [Italiano](README_it.md) · [Deutsch](README_de.md) · Français · [Español](README_es.md) ·
[Português](README_pt.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Čeština](README_cs.md) ·
[Русский](README_ru.md) · [日本語](README_ja.md) · [中文](README_zh.md)*

**Version 0.2.0** · Application Windows et Linux pour le [ESP32-S3-CAM_PDX DATV Beacon](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon)
· par IZ7PDX · GPL-3.0

Transforme n'importe quelle vidéo ou image en mire `.bin` pour la balise et la charge sur la carte par Wi-Fi ou
USB, sans ligne de commande.

> L'interface existe en **12 langues** (menu en haut à droite ; au premier lancement, la langue du système). Les captures ci-dessous montrent l'interface italienne : les libellés italiens sont cités en *italique*.

## Nouveautés de la 0.2.0

- **Chargement sur la microSD via Wi-Fi** (conseillé) : plusieurs mires sur la carte, mises en liste depuis le tableau de bord. Nécessite le firmware de la balise [v1.3.0](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon/releases) ou plus récent.
- Le `.bin` est dimensionné pour le multiplexeur TS de la v1.3.0 (plus de blocages vidéo de ~2 s sur les récepteurs en direct) et son nom porte le SR et le FEC minimaux : `NOM_SR_Min_500kS_FEC1-2.bin`.
- Champ libre d'incrustation *Frequenza/SR/FEC ecc.* (ex. `2375.000 MHz SR500 FEC1/2`), onglet *Telecontrollo* (tonalités sub-audio pour la télécommande de la balise).
- **12 langues** et un paquet **Linux** : `PDX_Beacon_Studio_v0.2.0_Linux_x86-64.tar.gz` (décompresser, lancer `PDX_Beacon_Studio/PDX_Beacon_Studio` ; sur certaines distributions Qt demande `libxcb-cursor0`).
- Mettez la balise au firmware **v1.3.0** : avec un firmware plus ancien, une mire proche de la capacité du TS peut se figer sur les récepteurs en direct ; là, chargez via *Wi-Fi, memoria della scheda* ou USB.
- 📄 PDF: [English](docs/PDX_Beacon_Studio_0.2.0_news.pdf) · [Italiano](docs/PDX_Beacon_Studio_0.2.0_novita.pdf)

## Télécharger et lancer

1. Télécharger `PDX_Beacon_Studio_v0.2.0_Windows.zip` depuis les [Releases](../../releases).
2. Le décompresser où l'on veut et lancer `PDX_Beacon_Studio.exe`. ffmpeg est inclus : rien d'autre à installer.

Windows peut signaler un éditeur inconnu (l'application n'est pas signée) : *Informations complémentaires →
Exécuter quand même*.

## 1. Créer le `.bin` de la balise (onglet *Monoscopio .bin*)

**Départ.** Sans source, l'application crée la mire standard (barres de couleur). Le panneau de droite contient
tous les réglages ; la barre *Stima* (estimation) indique la taille par rapport aux 3 Mo de la zone personnalisée.

![Onglet mire vide](docs/img/step1_start.jpg)

**Charger une vidéo ou une image.** La glisser sur la zone noire ou utiliser *Apri file…* (MP4, MOV, MKV, AVI,
JPG, PNG…). L'aperçu montre l'image telle qu'elle partira à l'antenne. Le curseur *Inizio* choisit le début de la
boucle ; *Durata del loop* fixe sa durée (19,2 s × 1–5) ; *Inquadratura 16:9* remplit en recadrant (*Riempi*) ou
garde l'image entière avec des bandes noires (*Intero*).

![Vidéo chargée](docs/img/step2_video.jpg)

**Audio.** *Sorgente* (source) : tonalité 1 kHz de la balise, son de la vidéo (*Audio del video*) ou fichier audio
(*File audio…*) ; *Qualità* 32–64 kbit/s.

![Source audio](docs/img/step4_audio.jpg)

**Émission.** *SR minimo* et *FEC più robusto* sont le débit de symboles le plus bas et le FEC le plus robuste avec
lesquels on émettra : le débit vidéo en est déduit, la mire passe donc avec tous les réglages égaux ou supérieurs.
L'estimation change aussitôt (ici 500 kS, FEC 1/2 → vidéo 354 kbit/s).

![Débit de symboles et FEC](docs/img/step3_sr_fec.jpg)

**Textes.** *QRZ e frequenza nell'immagine* écrit l'indicatif et la fréquence sur l'image ; *Fascia in basso*
ajoute une bande avec le compteur d'images (pratique pour voir les images perdues à la réception).

![Indicatif, fréquence et compteur](docs/img/step5_texts.jpg)

**Créer.** Appuyer sur *Crea monoscopio .bin*. À la fin, la ligne verte confirme le fichier (ici H.265, boucle
19,2 s, 480 images, 0,92 Mo : il tient dans les 3 Mo). *Anteprima* reconstruit le `.bin` en MP4, exactement ce que
la balise émettra ; *Carica sul beacon →* ouvre l'onglet de chargement avec le fichier déjà choisi.

![Mire créée](docs/img/step6_done.jpg)

## 2. La charger sur la balise (onglet *Carica sul beacon*)

La balise **ne doit pas émettre**. Choisir comment le PC dialogue avec la carte :

- **Wi-Fi (tableau de bord) :** connecter le PC au point d'accès de la balise `<INDICATIF>-BEACON` (actif seulement
  à émission arrêtée) ; l'adresse est `192.168.4.1`. C'est la voie la plus rapide. Mot de passe d'usine : `beacon13cm` (modifiable dans le tableau de bord).

**Balise sur le réseau domestique (firmware v1.3.0) :** l'adresse est donnée par le DHCP du routeur. Pour la trouver : **1)** dans la liste des appareils connectés au routeur, cherchez le nom `<indicatif>-beacon` — p. ex. `iz7pdx-b-beacon` pour IZ7PDX/B (beaucoup de routeurs répondent aussi à `http://iz7pdx-b-beacon`) ; **2)** dans le journal série au démarrage : `WEB rete fissa "…": pagina su http://192.168.x.y` ; **3)** dans le tableau de bord, onglet *RÉSEAU / SLOTS*, ligne *Maintenant*. Saisissez cette adresse dans le champ du Studio (au lieu de `192.168.4.1`). Conseil : réservez-la dans le routeur (réservation DHCP), elle ne changera plus.

![Chargement par Wi-Fi](docs/img/upload1_wifi.jpg)

- **USB (port COM) :** brancher le câble sur le port TTL (CH340) de la carte, appuyer sur *Aggiorna porte* et
  choisir le port (ici `COM5 USB-SERIAL CH340`). L'USB est lent : environ 5 Ko/s, ~6 minutes pour 2 Mo.

![Chargement par USB sur COM5](docs/img/upload2_usb_com.jpg)

Ensuite :

1. **Lire d'abord la carte :** *Leggi lo stato della scheda* liste son contenu (*Sulla scheda*) : mire standard,
   vidéo personnalisée, fond PiP standard, image personnalisée.
2. Vérifier le fichier dans *File da caricare* (ou le choisir avec *Sfoglia…*) et appuyer sur **Carica sul
   beacon**. Avant de remplacer ou d'effacer, l'application relit la carte et **nomme le fichier qui sera perdu**.
3. Dans le tableau de bord de la balise, régler *Monoscopio da trasmettere* = *video personalizzato* (ou *immagine
   personalizzata*), puis **Applica e salva**.

*Cancella video personalizzato* / *Cancella immagine personalizzata* effacent les fichiers personnalisés ; la mire
standard et le fond PiP standard sont protégés.

![État de la carte lu par USB](docs/img/upload3_board_status.jpg)

## Le logement microSD

![Dos de la carte avec le logement microSD](docs/img/board_back_microsd.jpg)

**Depuis le firmware v1.3.0 la balise utilise la microSD** (FAT32, dossier `beacon`) : jusqu'à 8 mires de 4 Mo chacune au plus, émises en rotation, une par cycle. Les charger avec *microSD via Wi-Fi (consigliato)* dans l'onglet *Carica sul beacon*, ou les copier avec un lecteur de cartes ; dans le tableau de bord, les cocher et fixer l'ordre (*Monoscopio da trasmettere* = liste microSD). La flash interne garde une vidéo (3 Mo) et une image personnalisées.

**Les transferts par Wi-Fi sont très rapides** — par le point d'accès de la balise comme par le réseau domestique : environ **570 Ko/s** mesurés, une mire de 2 Mo en **moins de 4 secondes** (en USB le même fichier prend environ 6 minutes).

![Carte microSD pour la balise](docs/img/microsd_card.jpg)

## Lancer depuis les sources

```
cd tools
python -m venv .venv
.venv\Scripts\python -m pip install -r ..\requirements.txt
.venv\Scripts\python studio\pdx_studio.py
```

ffmpeg avec libx265 doit être dans le PATH (par ex. `winget install Gyan.FFmpeg`).
Tests sans carte : `.venv\Scripts\python studio\test_studio_core.py` et `studio\test_gui.py`.
Construire le paquet : `powershell -ExecutionPolicy Bypass -File build_exe.ps1`.

## Fichiers

- `tools/studio/` — l'application (`pdx_studio.py` interface, `studio_core.py` logique, tests) ;
- `tools/make_es.py`, `make_bg.py`, `make_symbols.py`, `tools/dvbs2/` — copiés sans modification du dépôt de la
  balise (encodeur de mire, format d'image, tables de débit DVB-S2).

## Licence

GPL-3.0 (voir `LICENSE`). Composants tiers du paquet : [THIRD_PARTY.md](THIRD_PARTY.md).
Contact : iz7pdx@gmail.com
