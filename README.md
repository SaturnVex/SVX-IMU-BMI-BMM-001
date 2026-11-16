<p align="center"><strong>SATURNVEX · SENSOR MODULE</strong></p>

<!-- Product cover images; GitHub constrains content to the README panel width. -->
<p align="center"><img src="assets/images/SVX-IMU-BMI-BMM-001-Cover-1.jpg" width="100%" alt="SVX-IMU-BMI-BMM-001 BMI088 + BMM350 9DoF sensor module overview"></p>
<p align="center"><img src="assets/images/SVX-IMU-BMI-BMM-001-Cover-2.jpg" width="100%" alt="SVX-IMU-BMI-BMM-001 sensor specifications"></p>

# SVX-IMU-BMI-BMM — BMI088 + BMM350 9DoF Sensor Module

*SaturnVex™ — embedded hardware, firmware and Edge AI platforms*

A compact 9DoF sensor module that combines the Bosch BMI088 six-axis IMU — a high-vibration-robust accelerometer and gyroscope designed for drones and robotics — with the Bosch BMM350 three-axis magnetometer. Both sensors are wired to one 2 × 8 pin header: the BMI088 on SPI (separate accelerometer and gyroscope chip selects) or I²C with one data-ready line per sensor, the magnetometer on its own I²C bus with an interrupt. The module has no microcontroller; the host reads the sensors and runs the attitude / heading fusion.

## Product specifications

| Item | Specification |
|---|---|
| Product code | `SVX-IMU-BMI-BMM-001` |
| IMU | Bosch BMI088: 3-axis accelerometer ±3 / ±6 / ±12 / ±24 g (12.5–1600 Hz ODR), 3-axis gyroscope ±125 to ±2000 °/s (100–2000 Hz ODR) |
| Magnetometer | Bosch BMM350: 3-axis, ±2000 µT, up to 400 Hz ODR |
| IMU interface | SPI (SCK, SDI, SDO; CSB1 accelerometer, CSB2 gyroscope) or I²C, selected by PS; accelerometer INT1 and gyroscope INT3 |
| Magnetometer interface | Separate I²C bus (address 0x14) with data-ready interrupt |
| Connector | H1, 2 × 8 pins, 2.54 mm: GND, VIN, IMU bus, chip selects, PS and interrupts, magnetometer bus and interrupt |
| Logic level | 3.3 V; pull-ups on bus, chip-select and interrupt lines |
| Power | VIN 3.3–5.5 VDC; onboard 3.3 V (TPS79733) and 1.8 V (TPS79718) regulators |
| Board dimensions | About 21.6 × 21.6 mm |
| Test projects provided | BMI088 SPI (1 kHz) and BMM350 I²C examples with the SVX-MCU-STM32G474-001 as host |

Sensor figures are from the Bosch BMI088 (rev. 1.9) and BMM350 (rev. 1.27) datasheets; see the second cover image for noise, current and supply details.

## Documentation

| Resource | File |
|---|---|
| **Getting started (power, interfaces, H1 pinout)** | [Open](docs/README.md) |
| **Test projects** | [Browse tests](tests/README.md) |
| **Mechanical CAD** | [CAD files / STEP](cad/README.md) |
| **Download all available documentation and CAD** | [Download complete package](downloads/SVX-IMU-BMI-BMM-001_Complete_Resources.zip) |

## Test projects — host code on SVX-MCU-STM32G474-001

| Test | Test guide (PDF) | Source (ZIP) | Overview |
|---|---|---|---|
| 01 — BMI088 IMU (SPI, 1 kHz) | [Guide (STM32G474 Test 07)](https://github.com/SaturnVex/SVX-MCU-STM32G474-001/blob/main/tests/07-bmi088-spi1/SaturnVex_STM32G474_BMI088_Test_Guide_EN.pdf) | [Source (STM32G474 Test 07)](https://github.com/SaturnVex/SVX-MCU-STM32G474-001/raw/main/tests/07-bmi088-spi1/STM32G474_BMI088_1kHz_DRDY_SaturnVex.zip) | [Open](tests/01-bmi088-spi/README.md) |
| 02 — BMM350 Magnetometer (I²C) | [Guide (STM32G474 Test 08)](https://github.com/SaturnVex/SVX-MCU-STM32G474-001/blob/main/tests/08-bmm350-i2c2/SaturnVex_STM32G474_BMM350_Test_Guide_EN.pdf) | [Source (STM32G474 Test 08)](https://github.com/SaturnVex/SVX-MCU-STM32G474-001/raw/main/tests/08-bmm350-i2c2/STM32G474_BMM350_I2C2_SaturnVex.zip) | [Open](tests/02-bmm350-i2c/README.md) |

**Getting started:** the communication code for both sensors is in the [SVX-MCU-STM32G474-001](https://github.com/SaturnVex/SVX-MCU-STM32G474-001) repository: the [BMI088 SPI1 example](https://github.com/SaturnVex/SVX-MCU-STM32G474-001/tree/main/tests/07-bmi088-spi1) and the [BMM350 I2C2 example](https://github.com/SaturnVex/SVX-MCU-STM32G474-001/tree/main/tests/08-bmm350-i2c2). Each test page here lists the wiring from header H1 to the STM32G474 pins and the expected terminal output. Because the STM32G474 board carries its own on-board BMI088 on SPI1, wire this module's BMI088 to the SPI3 pins of the ICM-45686 example (PC10 / PC11 / PC12, PD2, PA15, PB5, plus PB15 for the second chip select) and move the pin definitions of the Test 07 project to SPI3; the driver code is unchanged.

## CAD data

Download the [STEP model](cad/SVX_IMU_BMI_BMM_001.step) for mechanical integration.

<p align="center"><img src="cad/SVX_IMU_BMI_BMM_001_CAD_3D_View.jpg" width="48%" alt="SVX-IMU-BMI-BMM-001 CAD rendering"> <img src="cad/SVX_IMU_BMI_BMM_001_CAD_Top_View.jpg" width="48%" alt="SVX-IMU-BMI-BMM-001 top view with H1 labels"></p>

## Complete download

[**Download the getting-started notes, test pages, STEP CAD and cover images**](downloads/SVX-IMU-BMI-BMM-001_Complete_Resources.zip).

You can alternatively use **Code → Download ZIP** in GitHub to download the repository.

## Where to Buy

For availability, pricing and purchase inquiries, contact **[support@saturnvex.com](mailto:support@saturnvex.com)**.

## Notes

- Sensor limits are IC datasheet specifications, not a validated module performance claim. The examples are functional tests, not a calibration report.
- The STM32G474 example projects keep their own licenses: SaturnVex files under BSD-3-Clause; the BMI088 driver sources (MIT notice), Bosch BMM350 SensorAPI, STMicroelectronics HAL and Arm CMSIS under their own terms.
- BMI088 and BMM350 are products of Bosch Sensortec GmbH. SaturnVex is not affiliated with Bosch Sensortec.
- All header I/O is 3.3 V logic. Connect wires only with the module powered off.

---
© 2026 **SaturnVex™** · [www.saturnvex.com](https://www.saturnvex.com) · support@saturnvex.com
