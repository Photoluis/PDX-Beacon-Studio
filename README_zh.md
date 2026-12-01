# PDX Beacon Studio

*[English](README.md) · [Italiano](README_it.md) · [Deutsch](README_de.md) · [Français](README_fr.md) ·
[Español](README_es.md) · [Português](README_pt.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) ·
[Čeština](README_cs.md) · [Русский](README_ru.md) · [日本語](README_ja.md) · 中文*

**版本 0.2.0** · 用于 [ESP32-S3-CAM_PDX DATV Beacon](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon) 的 Windows 和 Linux 应用
· 作者 IZ7PDX · GPL-3.0

把任意视频或图片转换成信标用的测试图 `.bin`，并通过 Wi-Fi 或 USB 写入电路板，无需命令行。

> 界面提供 **12 种语言**（右上角菜单；首次启动跟随系统语言）。下面的截图是意大利语界面，意大利语界面文字以*斜体*标出。

## 0.2.0 新功能

- **通过 Wi-Fi 上传到 microSD**（推荐）：板上可放多个测试图，在控制面板中排成播放列表。需要信标固件 [v1.3.0](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon/releases) 或更高版本。
- `.bin` 按 v1.3.0 的 TS 复用器确定码率（实时接收机上不再出现约 2 秒的画面停顿），文件名包含最低 SR 和 FEC：`NAME_SR_Min_500kS_FEC1-2.bin`。
- 叠加文字的自由字段 *Frequenza/SR/FEC ecc.*（例如 `2375.000 MHz SR500 FEC1/2`），*Telecontrollo* 选项卡（用于信标遥控的亚音频音调）。
- **12 种语言** 和 **Linux** 版本：`PDX_Beacon_Studio_v0.2.0_Linux_x86-64.tar.gz`（解压后运行 `PDX_Beacon_Studio/PDX_Beacon_Studio`；部分发行版的 Qt 需要 `libxcb-cursor0`）。
- 请把信标升级到固件 **v1.3.0**：旧固件下接近 TS 容量的测试图可能在实时接收机上卡顿；那时请用 *Wi-Fi, memoria della scheda* 或 USB 上传。
- 📄 PDF: [English](docs/PDX_Beacon_Studio_0.2.0_news.pdf) · [Italiano](docs/PDX_Beacon_Studio_0.2.0_novita.pdf)

## 下载与运行

1. 从 [Releases](../../releases) 下载 `PDX_Beacon_Studio_v0.2.0_Windows.zip`。
2. 解压到任意位置，运行 `PDX_Beacon_Studio.exe`。已附带 ffmpeg，无需再安装其他软件。

由于应用未经代码签名，Windows 可能提示"未知发布者"：*更多信息 → 仍要运行*。

## 1. 制作信标用 `.bin`（*Monoscopio .bin* 选项卡）

**开始。** 没有素材时，应用生成标准测试图（彩条）。右侧面板包含全部设置；*Stima*（估算）条显示文件大小相对于 3 MB 自定义区的占比。

![空白的测试图选项卡](docs/img/step1_start.jpg)

**载入视频或图片。** 拖到黑色区域，或使用 *Apri file…*（MP4、MOV、MKV、AVI、JPG、PNG 等）。预览显示画面播出时的样子。用 *Inizio* 滑块选择循环的起点；*Durata del loop* 设定循环长度（19.2 秒 × 1–5）；*Inquadratura 16:9* 选择裁切填满（*Riempi*）或保留完整画面加黑边（*Intero*）。

![已载入视频](docs/img/step2_video.jpg)

**音频。** *Sorgente*（来源）：信标的 1 kHz 音调、视频自带音频（*Audio del video*）或音频文件（*File audio…*）；*Qualità* 32–64 kbit/s。

![音频来源](docs/img/step4_audio.jpg)

**发射参数。** *SR minimo* 和 *FEC più robusto* 是发射时将使用的最低符号率和最强 FEC：视频码率由它们计算，因此在相同或更高的任何设置下测试图都能正常播放。估算值会立即更新（本例 500 kS、FEC 1/2 → 视频 354 kbit/s）。

![符号率与 FEC](docs/img/step3_sr_fec.jpg)

**文字。** *QRZ e frequenza nell'immagine* 在画面上写入呼号和频率；*Fascia in basso* 添加带帧计数器的底栏（便于在接收端发现丢帧）。

![呼号、频率与帧计数器](docs/img/step5_texts.jpg)

**生成。** 按 *Crea monoscopio .bin*。完成后绿色文字确认文件信息（本例 H.265、循环 19.2 秒、480 帧、0.92 MB：未超出 3 MB）。*Anteprima* 把 `.bin` 还原为 MP4，正是信标将要发射的内容；*Carica sul beacon →* 打开写入选项卡，并已选好该文件。

![测试图已生成](docs/img/step6_done.jpg)

## 2. 写入信标（*Carica sul beacon* 选项卡）

信标**不能处于发射状态**。选择电脑与电路板的连接方式：

- **Wi-Fi（控制面板）：** 将电脑连接到信标的热点 `<呼号>-BEACON`（仅在停止发射时开启）；地址为 `192.168.4.1`。这是较快的方式。出厂密码：`beacon13cm`（可在控制面板中修改）。

**信标接入家庭网络（固件 v1.3.0）：** 地址由路由器的 DHCP 分配。查找方法：**1)** 在路由器的已连接设备列表中找名为 `<呼号>-beacon` 的设备 —— 例如 IZ7PDX/B 对应 `iz7pdx-b-beacon`（很多路由器也可直接用 `http://iz7pdx-b-beacon` 访问）；**2)** 启动时的串口日志：`WEB rete fissa "…": pagina su http://192.168.x.y`；**3)** 控制面板的 *网络 / 时隙* 选项卡中的 *当前* 一行。把该地址填入 Studio 的地址栏（代替 `192.168.4.1`）。建议：在路由器中保留该地址（DHCP 保留），以后就不会变。

![通过 Wi-Fi 写入](docs/img/upload1_wifi.jpg)

- **USB（COM 端口）：** 将数据线接到电路板的 TTL 端口（CH340），按 *Aggiorna porte* 并选择端口（本例为 `COM5 USB-SERIAL CH340`）。USB 较慢：约 5 KB/s，2 MB 约需 6 分钟。

![通过 COM5 的 USB 写入](docs/img/upload2_usb_com.jpg)

然后：

1. **先读取电路板：** *Leggi lo stato della scheda* 列出板上内容（*Sulla scheda*）：标准测试图、自定义视频、标准画中画背景、自定义图片。
2. 检查 *File da caricare* 中的文件（或用 *Sfoglia…* 选择），按 **Carica sul beacon**。在替换或删除之前，应用会再次读取电路板，并**指出将被覆盖的文件名**。
3. 在信标的控制面板中把 *Monoscopio da trasmettere* 设为 *video personalizzato*（或 *immagine personalizzata*），然后按 **Applica e salva**。

*Cancella video personalizzato* / *Cancella immagine personalizzata* 删除自定义文件；标准测试图和标准画中画背景受保护，无法删除。

![通过 USB 读取的电路板状态](docs/img/upload3_board_status.jpg)

## microSD 卡槽

![带 microSD 卡槽的电路板背面](docs/img/board_back_microsd.jpg)

**从固件 v1.3.0 起信标使用 microSD**（FAT32，`beacon` 文件夹）：最多 8 个测试图，每个最多 4 MB，轮流发射，每个周期一个。可在 *Carica sul beacon* 选项卡中用 *microSD via Wi-Fi (consigliato)* 上传，或用读卡器复制；在控制面板中勾选并设定顺序（*Monoscopio da trasmettere* = microSD 播放列表）。内部闪存仍保存一个自定义视频（3 MB）和一张自定义图片。

**通过 Wi-Fi 传输非常快** —— 无论是信标热点还是家庭网络：实测约 **570 KB/s**，2 MB 的测试图 **不到 4 秒** 即可传完（通过 USB 同样的文件约需 6 分钟）。

![信标用的 microSD 卡](docs/img/microsd_card.jpg)

## 从源代码运行

```
cd tools
python -m venv .venv
.venv\Scripts\python -m pip install -r ..\requirements.txt
.venv\Scripts\python studio\pdx_studio.py
```

需要在 PATH 中提供支持 libx265 的 ffmpeg（例如 `winget install Gyan.FFmpeg`）。
无电路板测试：`.venv\Scripts\python studio\test_studio_core.py` 和 `studio\test_gui.py`。
打包：`powershell -ExecutionPolicy Bypass -File build_exe.ps1`。

## 文件

- `tools/studio/` — 应用本体（`pdx_studio.py` 界面、`studio_core.py` 逻辑、测试）；
- `tools/make_es.py`、`make_bg.py`、`make_symbols.py`、`tools/dvbs2/` — 原样复制自信标仓库（测试图编码器、图片格式、DVB-S2 码率表）。

## 许可证

GPL-3.0（见 `LICENSE`）。包内第三方组件：[THIRD_PARTY.md](THIRD_PARTY.md)。
联系方式：iz7pdx@gmail.com
