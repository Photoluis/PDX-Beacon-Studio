# PDX Beacon Studio

*[English](README.md) · [Italiano](README_it.md) · [Deutsch](README_de.md) · Français · [Español](README_es.md) ·
[Português](README_pt.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Čeština](README_cs.md) ·
[Русский](README_ru.md) · [日本語](README_ja.md) · [中文](README_zh.md)*

**Préversion 0.1.1** · Application Windows pour le [ESP32-S3-CAM_PDX DATV Beacon](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon)
· par IZ7PDX · GPL-3.0

Transforme n'importe quelle vidéo ou image en mire `.bin` pour la balise et la charge sur la carte par Wi-Fi ou
USB, sans ligne de commande.

> L'interface est pour l'instant en **italien** : les libellés italiens sont cités ci-dessous en *italique*. C'est
> une préversion : merci de signaler les problèmes dans les Issues.

## Télécharger et lancer

1. Télécharger `PDX_Beacon_Studio_v0.1.1-pre_Windows.zip` depuis les [Releases](../../releases).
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

**Émission.** *SR minimo* et *FEC più robusto* sont le débit de symboles le plus bas et le FEC le plus robuste avec
lesquels on émettra : le débit vidéo en est déduit, la mire passe donc avec tous les réglages égaux ou supérieurs.
L'estimation change aussitôt (ici 500 kS, FEC 1/2 → vidéo 354 kbit/s).

![Débit de symboles et FEC](docs/img/step3_sr_fec.jpg)

**Audio.** *Sorgente* (source) : tonalité 1 kHz de la balise, son de la vidéo (*Audio del video*) ou fichier audio
(*File audio…*) ; *Qualità* 32–64 kbit/s.

![Source audio](docs/img/step4_audio.jpg)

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

Le dos de la carte porte un logement microSD. **Le micrologiciel de la balise ne l'utilise pas encore** : les
mires sont dans la flash interne, avec la place pour une vidéo personnalisée (jusqu'à 3 Mo) et une image
personnalisée, donc chaque chargement remplace le précédent. Garder plusieurs vidéos sur la microSD et choisir dans
le tableau de bord une liste à émettre en rotation est à l'étude pour un futur micrologiciel.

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
