# XIAO ESP32-S3 Plus Terrain Classifier (ESP-IDF v5.x)

Zero-external-library ESP-IDF firmware that runs `best_model_data.h` (42 features, 15 decision trees, 4 classes: `concrete`, `corridor`, `lab`, `ramp`) on a Seeed XIAO ESP32-S3 Plus with a 1.14" ST7789 IPS display (`240x135`), LSM6DS3-compatible IMU, and PDM microphone.

## Pinout (configurable at top of `main/main.cpp`)
| Signal | GPIO | XIAO Pad |
|---|---|---|
| LCD CS | 3 | D2 |
| LCD DC | 4 | D3 |
| LCD SCK | 7 | D8 |
| LCD MOSI | 9 | D10 |
| LCD RST | 13 | D17 |
| LCD BL | 12 | D18 |
| IMU SDA | 5 | D4 |
| IMU SCL | 6 | D5 |
| PDM CLK | 1 | D0 (change to `42` for XIAO ESP32-S3 Sense onboard mic) |
| PDM DATA | 2 | D1 (change to `41` for XIAO ESP32-S3 Sense onboard mic) |

## Build, Flash, and Monitor
```bash
idf.py set-target esp32s3
idf.py build
idf.py -p COMx flash monitor
```
*(Replace `COMx` with your board's serial port, e.g., `/dev/ttyACM0` on Linux/macOS.)*

## Serial Output & Feature Calibration
- Every 200 ms, `idf.py monitor` logs the active class and vote distribution:
  `[CLASS] CORRIDOR (10/15, 66%) | C=2 Co=10 L=1 R=2 | |A|=1.02g |G|=8.4dps S=145`
- Type `f` and press Enter in the monitor to print all 42 live features (`F[00]`–`F[41]`).
- If `F[24]` (`MFCC_0_MEAN`) falls far outside `-790` to `-600` or `F[41]` (`SOUND_ENERGY`) falls far outside `1.4` to `9.2`, adjust `SOUND_SCALE` or `ENERGY_AS_SUM` at the top of `main/main.cpp`.
- If the display is upside down, set `LCD_FLIP180 = true` at the top of `main/main.cpp`.
