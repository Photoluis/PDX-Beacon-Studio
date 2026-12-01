# PDX Beacon Studio

*[English](README.md) · [Italiano](README_it.md) · [Deutsch](README_de.md) · [Français](README_fr.md) ·
[Español](README_es.md) · [Português](README_pt.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) ·
[Čeština](README_cs.md) · Русский · [日本語](README_ja.md) · [中文](README_zh.md)*

**Версия 0.2.0** · Программа для Windows и Linux к [ESP32-S3-CAM_PDX DATV Beacon](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon)
· автор IZ7PDX · GPL-3.0

Превращает любое видео или изображение в испытательную таблицу `.bin` для маяка и загружает её на плату по Wi-Fi
или USB, без командной строки.

> Интерфейс доступен на **12 языках** (меню справа вверху; при первом запуске — язык системы). Снимки экрана ниже показывают итальянский интерфейс: итальянские надписи приведены *курсивом*.

## Что нового в 0.2.0

- **Загрузка на microSD по Wi-Fi** (рекомендуется): несколько таблиц на плате, выстроенных в список в панели управления. Нужна прошивка маяка [v1.3.0](https://github.com/Photoluis/Esp32s3-cam-pdx-datv-beacon/releases) или новее.
- Файл `.bin` рассчитан на TS-мультиплексор v1.3.0 (больше нет остановок видео на ~2 с в живых приёмниках), а в имени указаны минимальные SR и FEC: `ИМЯ_SR_Min_500kS_FEC1-2.bin`.
- Свободное поле наложения *Frequenza/SR/FEC ecc.* (например `2375.000 MHz SR500 FEC1/2`), вкладка *Telecontrollo* (субтональные тоны для телеуправления маяком).
- **12 языков** и пакет для **Linux**: `PDX_Beacon_Studio_v0.2.0_Linux_x86-64.tar.gz` (распаковать и запустить `PDX_Beacon_Studio/PDX_Beacon_Studio`; в некоторых дистрибутивах Qt требует `libxcb-cursor0`).
- Обновите маяк до прошивки **v1.3.0**: со старой прошивкой таблица, близкая к ёмкости TS, может замирать в живых приёмниках; там загружайте через *Wi-Fi, memoria della scheda* или USB.
- 📄 PDF: [English](docs/PDX_Beacon_Studio_0.2.0_news.pdf) · [Italiano](docs/PDX_Beacon_Studio_0.2.0_novita.pdf)

## Загрузка и запуск

1. Скачайте `PDX_Beacon_Studio_v0.2.0_Windows.zip` из [Releases](../../releases).
2. Распакуйте в любое место и запустите `PDX_Beacon_Studio.exe`. ffmpeg входит в комплект: больше ничего
   устанавливать не нужно.

Windows может предупредить о неизвестном издателе (программа не подписана): *Подробнее → Выполнить в любом случае*.

## 1. Создание `.bin` для маяка (вкладка *Monoscopio .bin*)

**Начало.** Без источника программа создаёт стандартную таблицу (цветные полосы). Справа собраны все настройки;
полоса *Stima* (оценка) показывает размер относительно 3 МБ пользовательской области.

![Пустая вкладка таблицы](docs/img/step1_start.jpg)

**Загрузка видео или изображения.** Перетащите файл на чёрное поле или нажмите *Apri file…* (MP4, MOV, MKV, AVI,
JPG, PNG…). Предпросмотр показывает кадр так, как он уйдёт в эфир. Ползунком *Inizio* выбирается начало петли;
*Durata del loop* задаёт её длину (19,2 с × 1–5); *Inquadratura 16:9* заполняет кадр с обрезкой (*Riempi*) или
сохраняет изображение целиком с чёрными полосами (*Intero*).

![Видео загружено](docs/img/step2_video.jpg)

**Передача.** *SR minimo* и *FEC più robusto* — самая низкая символьная скорость и самый помехоустойчивый FEC, с
которыми вы будете передавать: из них вычисляется битрейт видео, поэтому таблица работает при всех таких же или
более высоких настройках. Оценка меняется сразу (здесь 500 kS, FEC 1/2 → видео 354 кбит/с).

![Символьная скорость и FEC](docs/img/step3_sr_fec.jpg)

**Звук.** *Sorgente* (источник): тон 1 кГц маяка, звук самого видео (*Audio del video*) или аудиофайл (*File
audio…*); *Qualità* 32–64 кбит/с.

![Источник звука](docs/img/step4_audio.jpg)

**Надписи.** *QRZ e frequenza nell'immagine* пишет позывной и частоту на изображении; *Fascia in basso* добавляет
полосу со счётчиком кадров (помогает увидеть потерянные кадры на приёмнике).

![Позывной, частота и счётчик кадров](docs/img/step5_texts.jpg)

**Создание.** Нажмите *Crea monoscopio .bin*. По окончании зелёная строка подтверждает файл (здесь H.265, петля
19,2 с, 480 кадров, 0,92 МБ: помещается в 3 МБ). *Anteprima* восстанавливает `.bin` в MP4 — ровно то, что передаст
маяк; *Carica sul beacon →* открывает вкладку загрузки с уже выбранным файлом.

![Таблица создана](docs/img/step6_done.jpg)

## 2. Загрузка в маяк (вкладка *Carica sul beacon*)

Маяк **не должен передавать**. Выберите способ связи компьютера с платой:

- **Wi-Fi (панель управления):** подключите компьютер к точке доступа маяка `<ПОЗЫВНОЙ>-BEACON` (работает только
  при остановленной передаче); адрес `192.168.4.1`. Это более быстрый способ. Заводской пароль: `beacon13cm` (меняется в панели управления).

![Загрузка по Wi-Fi](docs/img/upload1_wifi.jpg)

- **USB (COM-порт):** подключите кабель к TTL-порту (CH340) платы, нажмите *Aggiorna porte* и выберите порт (здесь
  `COM5 USB-SERIAL CH340`). USB медленный: около 5 КБ/с, ~6 минут на 2 МБ.

![Загрузка по USB через COM5](docs/img/upload2_usb_com.jpg)

Затем:

1. **Сначала прочитайте плату:** *Leggi lo stato della scheda* показывает содержимое (*Sulla scheda*):
   стандартная таблица, своё видео, стандартный фон PiP, своё изображение.
2. Проверьте файл в *File da caricare* (или выберите его через *Sfoglia…*) и нажмите **Carica sul beacon**. Перед
   заменой или удалением программа снова читает плату и **называет файл, который будет потерян**.
3. В панели управления маяка установите *Monoscopio da trasmettere* = *video personalizzato* (или *immagine
   personalizzata*), затем **Applica e salva**.

*Cancella video personalizzato* / *Cancella immagine personalizzata* удаляют пользовательские файлы; стандартная
таблица и стандартный фон PiP защищены.

![Состояние платы, прочитанное по USB](docs/img/upload3_board_status.jpg)

## Слот microSD

![Обратная сторона платы со слотом microSD](docs/img/board_back_microsd.jpg)

**С прошивки v1.3.0 маяк использует microSD** (FAT32, папка `beacon`): до 8 таблиц до 4 МБ каждая, передаются по очереди, по одной за цикл. Загружаются вариантом *microSD via Wi-Fi (consigliato)* на вкладке *Carica sul beacon* или копируются кардридером; в панели управления их отмечают и задают порядок (*Monoscopio da trasmettere* = список microSD). Внутренняя флеш-память по-прежнему хранит одно своё видео (3 МБ) и одно изображение.

## Запуск из исходников

```
cd tools
python -m venv .venv
.venv\Scripts\python -m pip install -r ..\requirements.txt
.venv\Scripts\python studio\pdx_studio.py
```

Нужен ffmpeg с libx265 в PATH (например, `winget install Gyan.FFmpeg`).
Тесты без платы: `.venv\Scripts\python studio\test_studio_core.py` и `studio\test_gui.py`.
Сборка пакета: `powershell -ExecutionPolicy Bypass -File build_exe.ps1`.

## Файлы

- `tools/studio/` — программа (`pdx_studio.py` интерфейс, `studio_core.py` логика, тесты);
- `tools/make_es.py`, `make_bg.py`, `make_symbols.py`, `tools/dvbs2/` — без изменений из репозитория маяка
  (кодер таблицы, формат изображения, таблицы скоростей DVB-S2).

## Лицензия

GPL-3.0 (см. `LICENSE`). Сторонние компоненты в пакете: [THIRD_PARTY.md](THIRD_PARTY.md).
Контакт: iz7pdx@gmail.com
