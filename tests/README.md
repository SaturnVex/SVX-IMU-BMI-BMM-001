# Test Projects

The module has no microcontroller. Both examples run on the [SVX-MCU-STM32G474-001](https://github.com/SaturnVex/SVX-MCU-STM32G474-001) board as host; each test page lists the wiring to header H1 and links to the matching STM32 guide and STM32CubeIDE project. The STM32G474 board has its own on-board BMI088 on SPI1, so Test 01 connects this module to the SPI3 pins of the ICM-45686 example (Test 04) and only the pin definitions of the BMI088 project change.

| # | Test | Host example | Documentation |
|---|---|---|---|
| 01 | BMI088 IMU (SPI, 1 kHz) | [STM32G474 Test 07 — BMI088 SPI1 1 kHz DRDY](https://github.com/SaturnVex/SVX-MCU-STM32G474-001/tree/main/tests/07-bmi088-spi1) | [Open test](./01-bmi088-spi/README.md) |
| 02 | BMM350 Magnetometer (I²C) | [STM32G474 Test 08 — BMM350 I2C2](https://github.com/SaturnVex/SVX-MCU-STM32G474-001/tree/main/tests/08-bmm350-i2c2) | [Open test](./02-bmm350-i2c/README.md) |

[← Product home](../README.md)
