# Energy monitor firmware

ESP32 firmware for a home energy monitor. It reads voltage, current, power, energy, frequency and power factor from a PZEM-004T v3 meter.

The Android app is in [energy-monitor-android](https://github.com/nhathoangbui123/energy-monitor-android).

## Status

`app_main` starts the PZEM reading task. The repository also has code for AWS IoT (`aws.c`), a Nextion display (`nextion.c`) and a buzzer (`buzzer.c`). `nextion.c` and `buzzer.c` are not in the build list yet; add them in `main/CMakeLists.txt` to use them.

## Wiring

| Part | ESP32 GPIO |
|---|---|
| PZEM TX, RX (UART1) | 4, 5 |
| Nextion TX, RX (UART2) | 23, 22 |
| Buzzer | 21 |
| Devices 1 to 4 | 26, 27, 32, 33 |
| All devices | 25 |

## Get the code

```bash
git clone --recursive https://github.com/nhathoangbui123/energy-monitor-firmware.git
```

## Settings

1. Create a device certificate in AWS IoT Core and save it as `main/certs/client.crt` and `main/certs/client.key`. Both files are ignored by Git, and the build needs them.
2. Run `idf.py menuconfig` to set the Wi-Fi network and the AWS IoT endpoint.

## Requirements

- ESP-IDF v4.4

## Build and flash

```bash
idf.py set-target esp32
idf.py build
idf.py -p PORT flash monitor
```
