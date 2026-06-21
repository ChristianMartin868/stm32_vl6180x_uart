# stm32_vl6180x_uart

STM32-Firmware (Bare-Metal / HAL), die einen **VL6180x** Time-of-Flight-
Abstandssensor per I²C ausliest und die Messwerte über UART ausgibt.
Studienprojekt aus dem Modul *Autonome Systeme* (2020).

> Reine Embedded-Firmware – **kein ROS**. STM32CubeMX/CubeIDE-Projekt.

## Funktionsweise

`Src/main.c`:

- Initialisiert per STM32-HAL: **I²C1** (400 kHz), **USART2** (115200 Baud, 8N1)
  und GPIO.
- Initialisiert den VL6180x (I²C-Adresse `0x52`) über `VL6180x_InitData` /
  `VL6180x_Prepare`; ein I/O-Expander schaltet den Sensor via
  `Expander_SetChipEn(1)` aktiv.
- In der Hauptschleife (alle ~10 ms):
  - `VL6180x_RangePollMeasurement` liest die Distanz,
  - bei `errorStatus == 0` wird `range_mm` in **zwei Bytes** kodiert
    (untere 5 Bit + Marker `0x20`, obere 5 Bit + Marker `0x40`) und per
    `HAL_UART_Transmit` gesendet,
  - im Fehlerfall werden `0xFF 0xFF` gesendet.

## Hardware / Peripherie

| Peripherie | Verwendung                                  |
|------------|---------------------------------------------|
| I²C1       | Kommunikation mit VL6180x (Adresse `0x52`)  |
| USART2     | Ausgabe der Distanz (115200 Baud)           |
| GPIO       | LED (LD2), Taster (B1), Expander-Enable      |

## Abhängigkeiten im Code

Dieser Auszug enthält nur `main.c`. Zum Bauen werden zusätzlich benötigt:

- `main.h` und die generierten STM32CubeMX-Dateien,
- die STM32-HAL-Treiber für die verwendete MCU-Familie,
- die VL6180x-Treiber-API: `vl6180x_api.h`, `vl6180x_userdef.h`
  sowie die Expander-Funktionen (`Expander_GPIO_Init`, `Expander_SetChipEn`).

## Bauen

In ein STM32CubeIDE-/CubeMX-Projekt für das passende Board einbinden und mit der
ARM-GCC-Toolchain übersetzen. Anschließend per ST-Link auf den Mikrocontroller
flashen.

## Lizenz

`Src/main.c` enthält STMicroelectronics-Boilerplate (BSD 3-Clause).
