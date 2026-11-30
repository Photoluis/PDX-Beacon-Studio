# PDX Beacon Studio

*[English](README.md) · [Italiano](README_it.md) · [Deutsch](README_de.md) · [Français](README_fr.md) ·
[Español](README_es.md) · [Português](README_pt.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) ·
[Čeština](README_cs.md) · [Русский](README_ru.md) · 日本語 · [中文](README_zh.md)*

**プレリリース 0.1.1** · [ESP32-S3-CAM_PDX DATV Beacon](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon) 用の Windows アプリ
· 作者 IZ7PDX · GPL-3.0

任意の動画や画像をビーコン用のテストパターン `.bin` に変換し、Wi-Fi または USB でボードに書き込みます。コマンドラインは不要です。

> 現在、画面表示は**イタリア語**のみです。以下ではイタリア語の表示を*斜体*で示します。プレリリースのため、問題は Issues で報告してください。

## ダウンロードと起動

1. [Releases](../../releases) から `PDX_Beacon_Studio_v0.1.1-pre_Windows.zip` をダウンロードします。
2. 任意の場所に展開し、`PDX_Beacon_Studio.exe` を起動します。ffmpeg が同梱されているため、ほかに何もインストールする必要はありません。

アプリはコード署名されていないため、Windows が「不明な発行元」と警告することがあります：*詳細情報 → 実行*。

## 1. ビーコン用 `.bin` を作る（タブ *Monoscopio .bin*）

**開始。** ソースがない場合は標準のテストパターン（カラーバー）を作ります。右側のパネルにすべての設定があり、*Stima*（見積もり）バーがカスタム領域 3 MB に対するサイズを示します。

![空のテストパターンタブ](docs/img/step1_start.jpg)

**動画または画像を読み込む。** 黒い領域にドラッグするか *Apri file…* を使います（MP4、MOV、MKV、AVI、JPG、PNG など）。プレビューには送信されるとおりのフレームが表示されます。*Inizio* スライダーでループの開始位置を選び、*Durata del loop* でループの長さ（19.2 秒 × 1〜5）を決めます。*Inquadratura 16:9* は切り抜いて画面を埋める（*Riempi*）か、黒帯付きで全体を残す（*Intero*）かを選びます。

![動画を読み込んだところ](docs/img/step2_video.jpg)

**送信設定。** *SR minimo* と *FEC più robusto* は、送信に使う最も低いシンボルレートと最も強い FEC です。これらから映像ビットレートを計算するので、それ以上のどの設定でもテストパターンが正しく再生されます。見積もりはすぐに更新されます（この例では 500 kS、FEC 1/2 → 映像 354 kbit/s）。

![シンボルレートと FEC](docs/img/step3_sr_fec.jpg)

**音声。** *Sorgente*（ソース）：ビーコンの 1 kHz トーン、動画の音声（*Audio del video*）、または音声ファイル（*File audio…*）。*Qualità* は 32〜64 kbit/s。

![音声ソース](docs/img/step4_audio.jpg)

**文字。** *QRZ e frequenza nell'immagine* はコールサインと周波数を画像に書き込みます。*Fascia in basso* はフレームカウンター付きの帯を追加します（受信側で欠落フレームを確認するのに便利です）。

![コールサイン、周波数、フレームカウンター](docs/img/step5_texts.jpg)

**作成。** *Crea monoscopio .bin* を押します。完了すると緑の行でファイルが確認されます（この例では H.265、ループ 19.2 秒、480 フレーム、0.92 MB：3 MB に収まります）。*Anteprima* は `.bin` を MP4 に戻して、ビーコンが送信する内容そのものを再生します。*Carica sul beacon →* はファイルを選択済みの状態で書き込みタブを開きます。

![テストパターン完成](docs/img/step6_done.jpg)

## 2. ビーコンに書き込む（タブ *Carica sul beacon*）

ビーコンは**送信していない**状態にしてください。PC とボードの接続方法を選びます：

- **Wi-Fi（ダッシュボード）：** PC をビーコンのアクセスポイント `<コールサイン>-BEACON` に接続します（送信停止中のみ有効）。アドレスは `192.168.4.1`。こちらの方が速い方法です。工場出荷時のパスワード：`beacon13cm`（ダッシュボードで変更できます）。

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

ボードの裏面には microSD スロットがあります。**ビーコンのファームウェアはまだこれを使っていません**。テストパターンはボード内蔵フラッシュに保存され、カスタム動画 1 本（最大 3 MB）とカスタム画像 1 枚の場所しかないため、書き込むたびに前のものが置き換わります。複数の動画を microSD に保存し、ダッシュボードで選んだプレイリストを順番に送信する機能は、今後のファームウェアに向けて検討中です。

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
