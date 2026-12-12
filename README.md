```
resource BEEPER 1 A15
resource MOTOR 1 A00        / FREED
resource MOTOR 2 A01        / FREED
resource MOTOR 3 A02        / FREED / MOTOR 1
resource MOTOR 4 A03        / FREED / MOTOR 2
resource LED_STRIP 1 B06    / FREED / SERVO 1 / AILERON
resource SERIAL_TX 1 A09
resource SERIAL_TX 2 B03    / FREED
resource SERIAL_TX 4 C10
resource SERIAL_RX 1 A10
resource SERIAL_RX 2 B04    / FREED / LED_STRIP
resource SERIAL_RX 4 C11
resource LPUART_TX 1 B10
resource LPUART_RX 1 B11
resource I2C_SCL 1 A13      / FREED / SERVO 2 / ELEVATOR
resource I2C_SDA 1 A14      / FREED / SERVO 3 / RUDDER
resource LED 1 B07
resource SPI_SCK 1 A05
resource SPI_SCK 2 B13
resource SPI_SCK 3 B03      / FREED
resource SPI_SDI 1 A06
resource SPI_SDI 2 B14
resource SPI_SDI 3 B04      / FREED
resource SPI_SDO 1 A07
resource SPI_SDO 2 B15
resource SPI_SDO 3 B05      / FREED
resource ADC_BATT 1 B02
resource ADC_CURR 1 B01
resource FLASH_CS 1 C06
resource OSD_CS 1 A08
resource GYRO_EXTI 1 A04
resource GYRO_CS 1 B00
````



# firmware
If you are building remotely:
> choose analog OSD Protocol and type **OSD_HD** in custom defines, to build firmware with both- digital and analog OSD 
> In other options add **Magnetometers**, **Position Hold**, **Altitude Hold**, **Servos**, **Wing**, **Flight Plan**

## notice
This repository includes third-party firmware binaries used by this FPV drone.

### Betaflight

Versions:
- `2026.12.1`
- `2026.12.2`

Included firmware:

- `betaflight_2026.12.1_STM32G474_TAKERG4AIO_472f7a2b.hex`
- `betaflight_2026.12.2_STM32G474_TAKERG4AIO_d3f386e7.hex`

These firmware files were generated using the official Betaflight Cloud
Build service.

Flight controller targets:

- `TAKERG4AIO`

Additional build options used for this project:

- Analog OSD
- `OSD_HD`
- Magnetometers (`MAG`)
- Position Hold (`POSITION_HOLD`)
- Altitude Hold (`ALTITUDE_HOLD`)
- Servos
- Wing
- Flight Plan

No modifications were made to the Betaflight source code by this repository.
The options listed above are compile-time options supported by the official
Betaflight build system.

Corresponding source:

https://github.com/betaflight/betaflight
Tag corresponding to firmware version.

Betaflight is distributed under the GNU General Public License version 3.
A copy of the GNU GPL v3 is included in this repository as `GPL-3.0.txt`.

### Bluejay

Version: `v0.21.0`

Included firmware:

- `J_H_15_48_v0.21.0.hex`

This is an unmodified Bluejay firmware binary from the upstream
`v0.21.0` release.

Corresponding source:

Bluejay repository, tag `v0.21.0`.

Bluejay is distributed under the GNU General Public License version 3.
A copy of the GNU GPL v3 is included in this repository as `LICENSE.txt`.

### Copyright and attribution

Betaflight and Bluejay are independent open-source projects.
Copyright remains with their respective authors and contributors.

This repository does not claim ownership of Betaflight or Bluejay and is
not affiliated with or endorsed by either project.

[Betaflight](https://github.com/betaflight/betaflight/tree/2025.12.2)

[Bluejay](https://github.com/bird-sanctuary/bluejay/tree/v0.21.0)
