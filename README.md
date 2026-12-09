# T-Dongle-S3 WiFi Deauther

A WiFi deauther / pentesting tool firmware for the **LilyGo T-Dongle S3** (ESP32-S3), with a single-button UI on the built-in ST7735 display.

Adapted from [mjlee111/esp32_wifi_deauther](https://github.com/mjlee111/esp32_wifi_deauther), which targets an ESP32-C3 Super Mini with an SSD1306 OLED. The hardware is different enough that this is a full rewrite — different SoC, different display driver, different display stack, and a single-button navigation model.

> ⚠️ **For educational use and authorized testing only.** Deauthentication attacks, beacon spam, and probe flooding are illegal to run against networks you do not own or lack explicit written permission to test. You are responsible for how you use this.

---

## Features

- **WiFi scan** — lists nearby networks (SSID, BSSID, channel, RSSI), up to 16
- **Deauth attack** — targeted; sends broadcast deauth + disassoc frames plus a spoofed-client deauth
- **Beacon spam** — 16 joke SSIDs, randomized MACs, hops channels 1–13
- **Probe flood** — wildcard probe requests, randomized MACs, channel hopping
- **Single-button navigation** on GPIO0 (the BOOT button):
  - **Short press** = next / cycle
  - **Long press** (≥600 ms) = select / stop
- Live packet counter and a status LED (GPIO39) that blinks during attacks

---

## Hardware

| | |
|---|---|
| Board | LilyGo T-Dongle S3 (ESP32-S3) |
| Display | ST7735 80×160 TFT (landscape) |
| Backlight | GPIO38 — **active LOW** |
| Nav button | GPIO0 (BOOT button) |
| Status LED | GPIO39 |

**TFT pins:** MOSI=3, SCLK=5, CS=4, DC=2, RST=1

---

## Why this doesn't use TFT_eSPI

The obvious path — TFT_eSPI with LilyGo's `Setup209_LilyGo_T_Dongle_S3.h` — did **not** produce a working display, even with the correct pins and setup selected. `tft.init()` would run without error but the panel stayed blank.

What actually works is driving the panel through **ESP-IDF's `esp_lcd` component** (`esp_lcd_new_panel_st7735`), exactly the way LilyGo's own factory firmware does it (see `examples/factory_screen` in the [LilyGo T-Dongle-S3 repo](https://github.com/Xinyuan-LilyGO/T-Dongle-S3)).

### Gotchas that cost the most time

1. **The backlight (GPIO38) is active LOW.** Driving it HIGH leaves the screen dark and makes a perfectly working firmware look dead. `LOW` = on.
2. The panel needs these quirks for correct landscape rendering:
   - `esp_lcd_panel_invert_color(panel, true)` (INVON)
   - `esp_lcd_panel_set_gap(panel, 1, 26)` (1px X, 26px Y offset)
   - `esp_lcd_panel_swap_xy(panel, true)`
   - `esp_lcd_panel_mirror(panel, false, true)`
3. Pixel data is pushed **byte-swapped** (little-endian) to the panel.
4. The ESP32 Arduino core **v2.0.14** (ESP-IDF v4.x) does **not** ship `esp_lcd_new_panel_st7735`, nor the newer color-order enums. So:
   - You must drop LilyGo's `esp_lcd_st7735.c` / `esp_lcd_st7735.h` into the sketch folder (see setup below).
   - Use the **older** IDF v4 enum name `ESP_LCD_COLOR_SPACE_BGR` (not `LCD_RGB_ELEMENT_ORDER_BGR`).

Text and drawing are handled by a tiny built-in 5×7 bitmap font and a full-screen framebuffer (`fb[]` → single `flushFB()`), so **no external display library is required**.

---

## Setup

### 1. Get LilyGo's ST7735 driver files

This sketch depends on two files from LilyGo's T-Dongle-S3 repo. Clone it and copy them into the sketch folder, right next to the `.ino`:

```bash
git clone https://github.com/Xinyuan-LilyGO/T-Dongle-S3.git
cp T-Dongle-S3/examples/factory_screen/esp_lcd_st7735.c  t_dongle_s3_deauther/
cp T-Dongle-S3/examples/factory_screen/esp_lcd_st7735.h  t_dongle_s3_deauther/
```

Your sketch folder should then contain:

```
t_dongle_s3_deauther/
├── t_dongle_s3_deauther.ino
├── esp_lcd_st7735.c     (from LilyGo, MIT)
└── esp_lcd_st7735.h     (from LilyGo, MIT)
```

> These two files are **not** committed to this repo to keep licensing clean — they're LilyGo's (MIT). The step above pulls them from the source.

### 2. Install the ESP32 board package

Use **esp32 by Espressif v2.0.14** in the Arduino IDE Boards Manager. Newer versions use a different ESP-IDF and the `esp_lcd_st7735` driver/enum names here won't match.

### 3. Arduino IDE board settings

| Setting | Value |
|---|---|
| Board | ESP32S3 Dev Module |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| PSRAM | OPI PSRAM |
| USB Mode | Hardware CDC and JTAG |
| Upload Mode | UART0 / Hardware CDC |
| USB CDC On Boot | Enabled |
| CPU Frequency | 240MHz |
| Flash Mode | QIO 80MHz |

### 4. Flash

1. Open `t_dongle_s3_deauther.ino` in the Arduino IDE with the settings above.
2. Enter download mode: **hold BOOT → plug in USB → release BOOT**.
3. Upload.
4. Unplug/replug USB (no BOOT) to boot into the firmware. You should see the splash screen, then the menu.

---

## Usage

Everything is driven by the one BOOT button:

- On the **menu**: short press to move the cursor, long press to select.
- **WiFi Scan** / **Deauth Attack** run a scan, then let you short-press to cycle targets and long-press to attack.
- **Beacon Spam** / **Probe Flood** start immediately on select.
- During any attack: **long press to stop**. You'll get a packet count + duration summary.

---

## Project layout

```
.
├── t_dongle_s3_deauther.ino   # the firmware
├── README.md
├── LICENSE
└── .gitignore
```

Plus the two LilyGo driver files you copy in during setup (gitignored).

---

## Credits

- Original concept: [mjlee111/esp32_wifi_deauther](https://github.com/mjlee111/esp32_wifi_deauther)
- Display driver: [Xinyuan-LilyGO/T-Dongle-S3](https://github.com/Xinyuan-LilyGO/T-Dongle-S3) (`esp_lcd_st7735`, MIT)
- T-Dongle-S3 port & single-button rewrite: cmhacks

## License

MIT — see [LICENSE](LICENSE). The bundled-at-setup `esp_lcd_st7735.c/.h` remain under LilyGo's MIT license and copyright.
