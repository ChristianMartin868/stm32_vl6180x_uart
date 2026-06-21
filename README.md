# stm32_vl6180x_uart

STM32 firmware (bare-metal / HAL) that reads a **VL6180x** time-of-flight
distance sensor over I²C and outputs the measurements over UART.
Study project from the *Autonomous Systems* module (2020).

> Pure embedded firmware — **no ROS**. STM32CubeMX/CubeIDE project.

## How it works

`Src/main.c`:

- Initialises, via the STM32 HAL: **I²C1** (400 kHz), **USART2** (115200 baud,
  8N1) and GPIO.
- Initialises the VL6180x (I²C address `0x52`) via `VL6180x_InitData` /
  `VL6180x_Prepare`; an I/O expander enables the sensor via
  `Expander_SetChipEn(1)`.
- In the main loop (every ~10 ms):
  - `VL6180x_RangePollMeasurement` reads the distance,
  - on `errorStatus == 0` the `range_mm` value is encoded into **two bytes**
    (low 5 bits + marker `0x20`, high 5 bits + marker `0x40`) and sent via
    `HAL_UART_Transmit`,
  - on error `0xFF 0xFF` is sent.

## Hardware / peripherals

| Peripheral | Use                                         |
|------------|---------------------------------------------|
| I²C1       | Communication with the VL6180x (address `0x52`) |
| USART2     | Distance output (115200 baud)               |
| GPIO       | LED (LD2), button (B1), expander enable     |

## Code dependencies

This excerpt contains only `main.c`. Building additionally requires:

- `main.h` and the generated STM32CubeMX files,
- the STM32 HAL drivers for the MCU family used,
- the VL6180x driver API: `vl6180x_api.h`, `vl6180x_userdef.h`
  and the expander functions (`Expander_GPIO_Init`, `Expander_SetChipEn`).

## Build

Add it to an STM32CubeIDE/CubeMX project for the matching board and compile with
the ARM-GCC toolchain. Then flash it onto the microcontroller via ST-Link.

## License

`Src/main.c` contains STMicroelectronics boilerplate (BSD 3-Clause).
