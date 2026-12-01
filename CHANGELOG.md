# Changelog

## 0.2.0 — 2026-12-01

For beacon firmware **v1.3.0** ("Full Release").
- **microSD via Wi-Fi** (recommended upload): `.bin` test cards up to 4 MB go into the `beacon` folder of the board's
  microSD; the beacon transmits them in rotation from a playlist set in the dashboard. *Wi-Fi, memoria della scheda*
  (3 MB area) and USB (now marked as not recommended: ~5 KB/s) remain.
- **Video sized for the v1.3.0 TS multiplexer** (`make_es.video_kbps` / `mux_need_bps`: target 90 % of the TS, automatic
  re-encode above 94 %): no more late video and ~2 s freezes on live receivers. At 125 kS FEC 1/2 a 25 fps video with
  audio no longer fits and the button stays disabled (use FEC 2/3 or higher).
- File name with minimum SR and FEC: `NAME_SR_Min_<SR>kS_FEC<x-y>.bin` (at most 47 characters, microSD-safe).
- Overlay field renamed **Frequency/SR/FEC etc.** (free text, 34 characters).
- **Telecontrol** tab (sub-audio tone pairs CH00–CH20 for the beacon's remote control: WAV, MP4, test card, 21 .ts for
  Pd4Pdx, check of any file).
- **Interface in 12 languages** (EN IT DE FR ES PT NL PL CS RU JA ZH), chosen at the top right (the app restarts).
- **Linux x86-64 package** (built by GitHub Actions, self-tested), files and folders opened in a cross-platform way,
  DejaVu Sans for the overlay on Linux.
- Tests: `test_i18n.py` (12 languages, same keys and placeholders), `test_tele_core.py`; the package self-test also
  checks the languages.

## 0.1.1-pre — 2026-11-08

**Fix — please update from 0.1.0-pre.**
- In 0.1.0-pre the results of background jobs were lost when the slot was a lambda: in the *Carica sul beacon* tab
  "Leggi lo stato della scheda", upload and erase never completed and the buttons stayed disabled (the monoscope tab
  was not affected). Jobs are now kept alive until their result is delivered.
- New interface test `tools/studio/test_gui.py` (offscreen): 50/50 results delivered (0/50 with 0.1.0-pre), monoscope
  created from the button.
- Verified with the GUI on beacon firmware v1.2.0 via USB: board status read, upload confirmation naming the file on
  the board.

## 0.1.0-pre — 2026-11-07

First pre-release.
- **Monoscopio .bin**: video or picture → PDXES001 monoscope (H.265 640x360, AAC), start point, loop 19.2 s × 1–5,
  fill/fit 16:9, audio tone / source / file, SR and FEC → video bitrate, optional callsign/frequency text and frame
  counter band, size estimate against 3 MB, MP4 preview of the `.bin`.
- **Carica sul beacon**: Wi-Fi (dashboard API) or USB (serial `MEDIAW`), board status, upload of the custom video or
  picture, erase; the board is read first and the confirmation names the file that will be replaced or erased.
- Tested with beacon firmware v1.2.0: USB upload of 0.53 MB and 1.92 MB monoscopes (about 5 KB/s). Wi-Fi upload not
  yet tested on hardware.
- Interface in Italian.
