# PDX Beacon Studio

*[English](README.md) · [Italiano](README_it.md) · [Deutsch](README_de.md) · [Français](README_fr.md) ·
[Español](README_es.md) · [Português](README_pt.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) ·
[Čeština](README_cs.md) · [Русский](README_ru.md) · 日本語 · [中文](README_zh.md)*

**バージョン 0.2.0** · [ESP32-S3-CAM_PDX DATV Beacon](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon) 用の Windows・Linux アプリ
· 作者 IZ7PDX · GPL-3.0

任意の動画や画像をビーコン用のテストパターン `.bin` に変換し、Wi-Fi または USB でボードに書き込みます。コマンドラインは不要です。

> 画面表示は **12 言語** に対応しています（右上のメニュー。初回はシステムの言語）。以下のスクリーンショットはイタリア語の画面で、イタリア語の表示は*斜体*で示しています。

## 0.2.0 の新機能

- **Wi-Fi で microSD に転送**（推奨）: ボードに複数のテストパターンを置き、ダッシュボードでプレイリストにします。ビーコンのファームウェア [v1.3.0](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon/releases) 以降が必要です。
- `.bin` は v1.3.0 の TS マルチプレクサに合わせて作られ（ライブ受信機での約 2 秒の映像停止がなくなります）、ファイル名に最小 SR と FEC が入ります: `NAME_SR_Min_500kS_FEC1-2.bin`。
- 重ね合わせの自由欄 *Frequenza/SR/FEC ecc.*（例 `2375.000 MHz SR500 FEC1/2`）、*Telecontrollo* タブ（ビーコンのリモート制御用サブオーディオトーン）。
- **12 言語** と **Linux** 版: `PDX_Beacon_Studio_v0.2.0_Linux_x86-64.tar.gz`（展開して `PDX_Beacon_Studio/PDX_Beacon_Studio` を実行。一部のディストリビューションでは Qt に `libxcb-cursor0` が必要です）。
- ビーコンをファームウェア **v1.3.0** に更新してください: 古いファームウェアでは TS の容量に近いテストパターンがライブ受信機で止まることがあります。その場合は *Wi-Fi, memoria della scheda* か USB で転送します。
- 📄 PDF: [English](docs/PDX_Beacon_Studio_0.2.0_news.pdf) · [Italiano](docs/PDX_Beacon_Studio_0.2.0_novita.pdf)

## ダウンロードと起動

1. [Releases](../../releases) から `PDX_Beacon_Studio_v0.2.0_Windows.zip` をダウンロードします。
2. 任意の場所に展開し、`PDX_Beacon_Studio.exe` を起動します。ffmpeg が同梱されているため、ほかに何もインストールする必要はありません。

アプリはコード署名されていないため、Windows が「不明な発行元」と警告することがあります：*詳細情報 → 実行*。

## 1. ビーコン用 `.bin` を作る（タブ *Monoscopio .bin*）

**開始。** ソースがない場合は標準のテストパターン（カラーバー）を作ります。右側のパネルにすべての設定があり、*Stima*（見積もり）バーがカスタム領域 3 MB に対するサイズを示します。

![空のテストパターンタブ](docs/img/step1_start.jpg)

**動画または画像を読み込む。** 黒い領域にドラッグするか *Apri file…* を使います（MP4、MOV、MKV、AVI、JPG、PNG など）。プレビューには送信されるとおりのフレームが表示されます。*Inizio* スライダーでループの開始位置を選び、*Durata del loop* でループの長さ（19.2 秒 × 1〜5）を決めます。*Inquadratura 16:9* は切り抜いて画面を埋める（*Riempi*）か、黒帯付きで全体を残す（*Intero*）かを選びます。

![動画を読み込んだところ](docs/img/step2_video.jpg)

**音声。** *Sorgente*（ソース）：ビーコンの 1 kHz トーン、動画の音声（*Audio del video*）、または音声ファイル（*File audio…*）。*Qualità* は 32〜64 kbit/s。

![音声ソース](docs/img/step4_audio.jpg)

**送信設定。** *SR minimo* と *FEC più robusto* は、送信に使う最も低いシンボルレートと最も強い FEC です。これらから映像ビットレートを計算するので、それ以上のどの設定でもテストパターンが正しく再生されます。見積もりはすぐに更新されます（この例では 500 kS、FEC 1/2 → 映像 354 kbit/s）。

![シンボルレートと FEC](docs/img/step3_sr_fec.jpg)

**文字。** *QRZ e frequenza nell'immagine* はコールサインと周波数を画像に書き込みます。*Fascia in basso* はフレームカウンター付きの帯を追加します（受信側で欠落フレームを確認するのに便利です）。

![コールサイン、周波数、フレームカウンター](docs/img/step5_texts.jpg)

**作成。** *Crea monoscopio .bin* を押します。完了すると緑の行でファイルが確認されます（この例では H.265、ループ 19.2 秒、480 フレーム、0.92 MB：3 MB に収まります）。*Anteprima* は `.bin` を MP4 に戻して、ビーコンが送信する内容そのものを再生します。*Carica sul beacon →* はファイルを選択済みの状態で書き込みタブを開きます。

![テストパターン完成](docs/img/step6_done.jpg)

## 2. ビーコンに書き込む（タブ *Carica sul beacon*）

ビーコンは**送信していない**状態にしてください。PC とボードの接続方法を選びます：

- **Wi-Fi（ダッシュボード）：** PC をビーコンのアクセスポイント `<コールサイン>-BEACON` に接続します（送信停止中のみ有効）。アドレスは `192.168.4.1`。こちらの方が速い方法です。工場出荷時のパスワード：`beacon13cm`（ダッシュボードで変更できます）。

**自宅ネットワーク上のビーコン（ファームウェア v1.3.0）:** アドレスはルーターの DHCP が割り当てます。見つけ方: **1)** ルーターの接続機器一覧で `<コールサイン>-beacon` という名前を探します — 例: IZ7PDX/B なら `iz7pdx-b-beacon`（多くのルーターは `http://iz7pdx-b-beacon` でも応答します）。**2)** 起動時のシリアルログ: `WEB rete fissa "…": pagina su http://192.168.x.y`。**3)** ダッシュボードの *ネットワーク / スロット* タブ、*現在* の行。そのアドレスを Studio の欄に入力します（`192.168.4.1` の代わりに）。ヒント: ルーターで予約（DHCP 予約）しておけばアドレスは変わりません。

![Wi-Fi で書き込み](docs/img/upload1_wifi.jpg)

- **USB（COM ポート）：** ボードの TTL ポート（CH340）にケーブルをつなぎ、*Aggiorna porte* を押してポートを選びます（この例では `COM5 USB-SERIAL CH340`）。USB は遅く、約 5 KB/s（2 MB で約 6 分）です。

![COM5 経由の USB 書き込み](docs/img/upload2_usb_com.jpg)

続いて：

1. **まずボードを読む：** *Leggi lo stato della scheda* でボードの内容（*Sulla scheda*）が表示されます：標準テストパターン、カスタム動画、標準 PiP 背景、カスタム画像。
2. *File da caricare* のファイルを確認し（または *Sfoglia…* で選び）、**Carica sul beacon** を押します。置き換えや消去の前に、アプリはボードを読み直し、**失われるファイルの名前を表示**します。
3. ビーコンのダッシュボードで *Monoscopio da trasmettere* = *video personalizzato*（または *immagine personalizzata*）に設定し、**Applica e salva** を押します。

*Cancella video personalizzato* / *Cancella immagine personalizzata* はカスタムファイルを消去します。標準テストパターンと標準 PiP 背景は保護されています。

![USB で読み取ったボードの状態](docs/img/upload3_board_status.jpg)

## microSD スロット

![microSD スロットのあるボード裏面](docs/img/board_back_microsd.jpg)

**ファームウェア v1.3.0 からビーコンは microSD を使います**（FAT32、`beacon` フォルダー）: 1 個 4 MB までのテストパターンを最大 8 個、サイクルごとに 1 個ずつ順番に送信します。*Carica sul beacon* タブの *microSD via Wi-Fi (consigliato)* で転送するか、カードリーダーでコピーし、ダッシュボードでチェックして順番を決めます（*Monoscopio da trasmettere* = microSD プレイリスト）。内蔵フラッシュには引き続きカスタム動画（3 MB）とカスタム画像を 1 つずつ保存できます。

**Wi-Fi での転送はとても速い** — ビーコンのホットスポットでも自宅ネットワークでも、実測約 **570 KB/s**、2 MB のテストパターンが **4 秒以内** に転送できます（USB では同じファイルに約 6 分かかります）。

![ビーコン用の microSD カード](docs/img/microsd_card.jpg)

## ソースから実行

```
cd tools
python -m venv .venv
.venv\Scripts\python -m pip install -r ..\requirements.txt
.venv\Scripts\python studio\pdx_studio.py
```

libx265 対応の ffmpeg が PATH に必要です（例：`winget install Gyan.FFmpeg`）。
ボードなしのテスト：`.venv\Scripts\python studio\test_studio_core.py` と `studio\test_gui.py`。
パッケージの作成：`powershell -ExecutionPolicy Bypass -File build_exe.ps1`。

## ファイル

- `tools/studio/` — アプリ本体（`pdx_studio.py` 画面、`studio_core.py` 処理、テスト）
- `tools/make_es.py`、`make_bg.py`、`make_symbols.py`、`tools/dvbs2/` — ビーコンのリポジトリから変更なしでコピー（テストパターンのエンコーダー、画像形式、DVB-S2 レート表）

## ライセンス

GPL-3.0（`LICENSE` を参照）。パッケージに含まれるサードパーティ製コンポーネント：[THIRD_PARTY.md](THIRD_PARTY.md)。
連絡先：iz7pdx@gmail.com
