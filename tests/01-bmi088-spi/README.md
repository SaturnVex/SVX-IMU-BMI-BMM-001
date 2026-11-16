# BMI088 IMU (SPI) Test

**Module:** `SVX-IMU-BMI-BMM-001` · **Sensor:** Bosch BMI088 six-axis IMU · **Host:** `SVX-MCU-STM32G474-001`

Verifies the BMI088 on this module: SPI communication with the accelerometer and gyroscope, chip-ID check, initialization, 1 kHz timer-driven sampling, the accelerometer and gyroscope data-ready interrupts and live acceleration / angular-rate / temperature data.

## Reference code

The communication code is the SaturnVex STM32G474 BMI088 example. Use its guide and STM32CubeIDE project; only the pin assignment changes (see Connections):

- [SVX-MCU-STM32G474-001 · Test 07 — BMI088 SPI1 1 kHz DRDY](https://github.com/SaturnVex/SVX-MCU-STM32G474-001/tree/main/tests/07-bmi088-spi1)
- [Test guide (PDF)](https://github.com/SaturnVex/SVX-MCU-STM32G474-001/blob/main/tests/07-bmi088-spi1/SaturnVex_STM32G474_BMI088_Test_Guide_EN.pdf)
- [STM32CubeIDE source project (ZIP)](https://github.com/SaturnVex/SVX-MCU-STM32G474-001/raw/main/tests/07-bmi088-spi1/STM32G474_BMI088_1kHz_DRDY_SaturnVex.zip)

The project drives PS low for SPI mode, checks the accelerometer and gyroscope chip IDs, configures both sensors (`bmi088.c`), samples them in the foreground on a 1 kHz TIM6 tick and counts the two data-ready interrupts on EXTI.

## Connections

The SVX-MCU-STM32G474-001 already has an **on-board BMI088** on SPI1 (PA4–PA7, PC4 / PC5, PB0 / PB1), so this module is connected to the **SPI3 pins used by the [ICM-45686 example (Test 04)](https://github.com/SaturnVex/SVX-MCU-STM32G474-001/tree/main/tests/04-icm45686-spi3)** instead. Do not connect an ICM-45686 module at the same time.

| Module H1 pin | Signal | SVX-MCU-STM32G474-001 | Same pin in the ICM-45686 example |
|---|---|---|---|
| 9 | SCL_SCK (SPI SCK) | SPI3_SCK — PC10 | ICM SCK |
| 5 | SDO (SPI MISO) | SPI3_MISO — PC11 | ICM MISO |
| 7 | SDA_SDI (SPI MOSI) | SPI3_MOSI — PC12 | ICM MOSI |
| 15 | CSB1 (accelerometer CS) | PD2 | ICM CS |
| 13 | CSB2 (gyroscope CS) | IO_1 — PB15 | — (extra chip select) |
| 8 | A_INT1 (accelerometer data ready) | IO_2 — PA15 | ICM INT1 |
| 10 | G_INT3 (gyroscope data ready) | IO_3 — PB5 | ICM INT2 |
| 11 | PS (low = SPI) | GND | — |
| 1 / 2 | GND | GND | GND |
| 3 | VIN, 3.3–5.5 V | 3.3 V or 5 V supply | VIN |

**Adapting the Test 07 project:** the driver code (`bmi088.c`) and the test procedure stay the same; only the pin assignment moves from SPI1 to SPI3. In STM32CubeIDE (`.ioc`, or directly in `main.h` / `main.c`):

- use SPI3 on PC10 / PC11 / PC12 with the same SPI mode and clock settings as the original SPI1 configuration, and pass the SPI3 handle to the BMI088 driver;
- `SPI1_CS1` → PD2, `SPI1_CS2` → PB15 (GPIO outputs, idle high);
- `SPI1_A_INT1` → PA15 and `SPI1_G_INT3` → PB5 as EXTI inputs; update the pin numbers in `HAL_GPIO_EXTI_Callback` (GPIO_PIN_15 / GPIO_PIN_5) and enable the matching EXTI interrupt lines;
- PS is tied to GND on the wiring, so the `SPI1_PS` output can be left unused.

Notes:

- All signals are 3.3 V logic; CSB1, CSB2, SCK, SDI, A_INT1 and G_INT3 have 10 kΩ pull-ups on the module. PS has no pull resistor and must be tied low (or driven low) for SPI.
- With any other host MCU, the same wiring applies; port the SPI read / write and GPIO functions of `bmi088.c`.
- The BMM350 pins (12 / 14 / 16 to PA9 / PA8 / PB6) do not share any pin with this wiring and can stay connected for [Test 02](../02-bmm350-i2c/README.md).

## Run this test

1. Power off both boards and make the connections above with short wires.
2. Import the STM32G474 BMI088 project as described in its guide, move the pin definitions to SPI3 as listed above, then build and flash.
3. Open a 115200-baud terminal on the STM32G474 USART2 (PB3 TX) and restart the board.
4. Check the output against the acceptance criteria below.

## Acceptance

Output format (values depend on orientation and motion):

```
=== STM32G474 BMI088 SPI1 ===
BMI088 chip IDs OK, initialized
TIM6 tick 1 kHz, SPI in foreground, DRDY counters, report 1 Hz
TIM6 ticks/s = ...  ACC DRDY/s = ...  GYR DRDY/s = ...
Samples OK/s = ...  SPI errors/s = ...  Missed ticks/s = ...
Ax=... Ay=... Az=... Gx=... Gy=... Gz=... T=...
```

**PASS:** `BMI088 chip IDs OK`, acceleration and rotation values that change with movement, periodic counters for both data-ready interrupts, `SPI errors/s = 0` in normal operation, and LED1 / LED2 alternating. The 1 kHz timer cadence does not guarantee 1000 completed samples per second.

The STM32G474 project keeps its own licenses: SaturnVex files under BSD-3-Clause, the BMI088 driver sources under their MIT notice, STMicroelectronics HAL and Arm CMSIS under their own terms.

[← All tests](../README.md) · [← Product home](../../README.md)
