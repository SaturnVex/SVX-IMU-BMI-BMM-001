# Getting Started

The module has no microcontroller: a host MCU reads the BMI088 (6-axis IMU: accelerometer + gyroscope) and the BMM350 (3-axis magnetometer) and runs any sensor fusion.

1. **Power.** Apply 3.3–5.5 VDC to VIN (H1 pin 3) and GND (pins 1 / 2). Onboard regulators supply 3.3 V to the BMI088 and the I/O, and 1.8 V to the BMM350 core.
2. **Use 3.3 V logic.** All H1 signals are 3.3 V. CSB1, CSB2, SCL_SCK, SDA_SDI, A_INT1 and G_INT3 have 10 kΩ pull-ups; BMM_SCK, BMM_SDA and BMM_INT have 1 kΩ pull-ups.
3. **Select the BMI088 interface with PS (pin 11).** PS has no pull resistor on the module, so the host must drive or tie it:
   - **SPI (PS low):** CSB1 selects the accelerometer and CSB2 the gyroscope; SCK, SDI and SDO are shared.
   - **I²C (PS high):** use SCL / SDA; SDO selects the addresses — SDO high: accelerometer 0x19, gyroscope 0x69; SDO low: 0x18 / 0x68. CSB1 and CSB2 are not used.
4. **Magnetometer.** The BMM350 has its own I²C bus on pins 12 / 14 with interrupt on pin 16; ADSEL is tied to GND, so its 7-bit address is **0x14**.
5. **Run the examples.** The [test projects](../tests/README.md) use the SaturnVex STM32G474 board as host.

## H1 pinout (2 × 8, 2.54 mm)

| H1 pin | Signal | H1 pin | Signal |
|---|---|---|---|
| 1 | GND | 2 | GND |
| 3 | VIN (3.3–5.5 VDC) | 4 | — (not connected) |
| 5 | SDO — BMI088 SPI MISO (accel + gyro) / I²C address select | 6 | — (not connected) |
| 7 | SDA_SDI — BMI088 I²C SDA / SPI MOSI | 8 | A_INT1 — accelerometer interrupt INT1 |
| 9 | SCL_SCK — BMI088 I²C SCL / SPI SCK | 10 | G_INT3 — gyroscope interrupt INT3 |
| 11 | PS — protocol select (low = SPI, high = I²C) | 12 | BMM_SCK — BMM350 I²C SCL |
| 13 | CSB2 — gyroscope SPI chip select | 14 | BMM_SDA — BMM350 I²C SDA |
| 15 | CSB1 — accelerometer SPI chip select | 16 | BMM_INT — BMM350 interrupt |

Sensor axes are printed on the PCB next to U1 (BMI088) and U2 (BMM350).

[← Product home](../README.md)
