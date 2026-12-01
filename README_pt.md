# PDX Beacon Studio

*[English](README.md) · [Italiano](README_it.md) · [Deutsch](README_de.md) · [Français](README_fr.md) ·
[Español](README_es.md) · Português · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Čeština](README_cs.md) ·
[Русский](README_ru.md) · [日本語](README_ja.md) · [中文](README_zh.md)*

**Versão 0.2.0** · Aplicação Windows e Linux para o [ESP32-S3-CAM_PDX DATV Beacon](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon)
· de IZ7PDX · GPL-3.0

Transforma qualquer vídeo ou imagem num padrão de teste `.bin` para o farol e carrega-o na placa por Wi-Fi ou USB,
sem linha de comandos.

> A interface está disponível em **12 idiomas** (menu no canto superior direito; da primeira vez segue o idioma do sistema). As capturas abaixo mostram a interface italiana: as etiquetas italianas aparecem em *itálico*.

## Novidades da 0.2.0

- **Carregamento na microSD por Wi-Fi** (recomendado): vários padrões de teste na placa, postos em lista no painel. Requer o firmware do beacon [v1.3.0](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon/releases) ou posterior.
- O `.bin` é dimensionado para o multiplexador TS da v1.3.0 (acabaram as paragens de vídeo de ~2 s nos recetores em direto) e o nome traz o SR e o FEC mínimos: `NOME_SR_Min_500kS_FEC1-2.bin`.
- Campo livre de sobreposição *Frequenza/SR/FEC ecc.* (ex. `2375.000 MHz SR500 FEC1/2`), separador *Telecontrollo* (tons subáudio para o telecomando do beacon).
- **12 idiomas** e um pacote **Linux**: `PDX_Beacon_Studio_v0.2.0_Linux_x86-64.tar.gz` (extrair e executar `PDX_Beacon_Studio/PDX_Beacon_Studio`; em algumas distribuições o Qt pede `libxcb-cursor0`).
- Atualize o beacon para o firmware **v1.3.0**: com firmware anterior um padrão próximo da capacidade do TS pode parar nos recetores em direto; aí carregue por *Wi-Fi, memoria della scheda* ou USB.
- 📄 PDF: [English](docs/PDX_Beacon_Studio_0.2.0_news.pdf) · [Italiano](docs/PDX_Beacon_Studio_0.2.0_novita.pdf)

## Descarregar e executar

1. Descarregue `PDX_Beacon_Studio_v0.2.0_Windows.zip` em [Releases](../../releases).
2. Descompacte onde quiser e execute `PDX_Beacon_Studio.exe`. O ffmpeg está incluído: não é preciso instalar mais
   nada.

O Windows pode avisar que o editor é desconhecido (a aplicação não está assinada): *Mais informações → Executar
mesmo assim*.

## 1. Criar o `.bin` do farol (separador *Monoscopio .bin*)

**Início.** Sem fonte, a aplicação cria o padrão de teste normal (barras de cor). O painel da direita reúne todas
as definições; a barra *Stima* (estimativa) mostra o tamanho face aos 3 MB da área personalizada.

![Separador vazio](docs/img/step1_start.jpg)

**Carregar um vídeo ou uma imagem.** Arraste-o para a área preta ou use *Apri file…* (MP4, MOV, MKV, AVI, JPG,
PNG…). A pré-visualização mostra o fotograma como irá para o ar. Com o cursor *Inizio* escolhe onde começa o ciclo;
*Durata del loop* fixa a duração (19,2 s × 1–5); *Inquadratura 16:9* preenche recortando (*Riempi*) ou mantém a
imagem inteira com barras pretas (*Intero*).

![Vídeo carregado](docs/img/step2_video.jpg)

**Áudio.** *Sorgente* (fonte): tom de 1 kHz do farol, áudio do vídeo (*Audio del video*) ou um ficheiro de áudio
(*File audio…*); *Qualità* 32–64 kbit/s.

![Fonte de áudio](docs/img/step4_audio.jpg)

**Transmissão.** *SR minimo* e *FEC più robusto* são a taxa de símbolos mais baixa e o FEC mais robusto com que se
vai transmitir: deles se calcula a taxa de bits do vídeo, por isso o padrão funciona com todas as definições iguais
ou superiores. A estimativa muda logo (aqui 500 kS, FEC 1/2 → vídeo 354 kbit/s).

![Taxa de símbolos e FEC](docs/img/step3_sr_fec.jpg)

**Textos.** *QRZ e frequenza nell'immagine* escreve o indicativo e a frequência na imagem; *Fascia in basso*
acrescenta uma faixa com o contador de fotogramas (útil para ver fotogramas perdidos na receção).

![Indicativo, frequência e contador](docs/img/step5_texts.jpg)

**Criar.** Prima *Crea monoscopio .bin*. No fim, a linha verde confirma o ficheiro (aqui H.265, ciclo 19,2 s,
480 fotogramas, 0,92 MB: cabe nos 3 MB). *Anteprima* reconstrói o `.bin` em MP4, exatamente o que o farol vai
transmitir; *Carica sul beacon →* abre o separador de carregamento com o ficheiro já escolhido.

![Padrão criado](docs/img/step6_done.jpg)

## 2. Carregá-lo no farol (separador *Carica sul beacon*)

O farol **não pode estar a transmitir**. Escolha como o PC comunica com a placa:

- **Wi-Fi (painel):** ligue o PC ao ponto de acesso do farol `<INDICATIVO>-BEACON` (ativo só com a TX parada); o
  endereço é `192.168.4.1`. É o caminho mais rápido. Palavra-passe de fábrica: `beacon13cm` (altera-se no painel).

**Beacon na rede de casa (firmware v1.3.0):** o endereço é atribuído pelo DHCP do router. Para o encontrar: **1)** na lista de dispositivos ligados ao router procure o nome `<indicativo>-beacon` — ex. `iz7pdx-b-beacon` para IZ7PDX/B (muitos routers respondem também em `http://iz7pdx-b-beacon`); **2)** no registo série ao arrancar: `WEB rete fissa "…": pagina su http://192.168.x.y`; **3)** no painel, separador *REDE / SLOTS*, linha *Agora*. Escreva esse endereço no campo do Studio (em vez de `192.168.4.1`). Conselho: reserve-o no router (reserva DHCP), assim nunca muda.

![Carregamento por Wi-Fi](docs/img/upload1_wifi.jpg)

- **USB (porta COM):** ligue o cabo à porta TTL (CH340) da placa, prima *Aggiorna porte* e escolha a porta (aqui
  `COM5 USB-SERIAL CH340`). O USB é lento: cerca de 5 KB/s, ~6 minutos para 2 MB.

![Carregamento por USB na COM5](docs/img/upload2_usb_com.jpg)

Depois:

1. **Leia primeiro a placa:** *Leggi lo stato della scheda* mostra o conteúdo (*Sulla scheda*): padrão normal,
   vídeo personalizado, fundo PiP normal, imagem personalizada.
2. Confirme o ficheiro em *File da caricare* (ou escolha-o com *Sfoglia…*) e prima **Carica sul beacon**. Antes de
   substituir ou apagar, a aplicação volta a ler a placa e **indica o ficheiro que será perdido**.
3. No painel do farol defina *Monoscopio da trasmettere* = *video personalizzato* (ou *immagine personalizzata*) e
   depois **Applica e salva**.

*Cancella video personalizzato* / *Cancella immagine personalizzata* apagam os ficheiros personalizados; o padrão
normal e o fundo PiP normal estão protegidos.

![Estado da placa lido por USB](docs/img/upload3_board_status.jpg)

## A ranhura microSD

![Traseira da placa com a ranhura microSD](docs/img/board_back_microsd.jpg)

**A partir do firmware v1.3.0 o beacon usa a microSD** (FAT32, pasta `beacon`): até 8 padrões de teste de até 4 MB cada, transmitidos à vez, um por ciclo. Carregam-se com *microSD via Wi-Fi (consigliato)* no separador *Carica sul beacon*, ou copiam-se com um leitor de cartões; no painel assinalam-se e define-se a ordem (*Monoscopio da trasmettere* = lista microSD). A flash interna guarda um vídeo (3 MB) e uma imagem personalizados.

**As transferências por Wi-Fi são rapidíssimas** — pelo hotspot do beacon ou pela rede de casa: cerca de **570 KB/s** medidos, um padrão de 2 MB em **menos de 4 segundos** (por USB o mesmo ficheiro demora cerca de 6 minutos).

![Cartão microSD para o beacon](docs/img/microsd_card.jpg)

## Executar a partir do código-fonte

```
cd tools
python -m venv .venv
.venv\Scripts\python -m pip install -r ..\requirements.txt
.venv\Scripts\python studio\pdx_studio.py
```

É preciso o ffmpeg com libx265 no PATH (por ex. `winget install Gyan.FFmpeg`).
Testes sem placa: `.venv\Scripts\python studio\test_studio_core.py` e `studio\test_gui.py`.
Criar o pacote: `powershell -ExecutionPolicy Bypass -File build_exe.ps1`.

## Ficheiros

- `tools/studio/` — a aplicação (`pdx_studio.py` interface, `studio_core.py` lógica, testes);
- `tools/make_es.py`, `make_bg.py`, `make_symbols.py`, `tools/dvbs2/` — copiados sem alterações do repositório do
  farol (codificador do padrão, formato de imagem, tabelas de taxas DVB-S2).

## Licença

GPL-3.0 (ver `LICENSE`). Componentes de terceiros no pacote: [THIRD_PARTY.md](THIRD_PARTY.md).
Contacto: iz7pdx@gmail.com
