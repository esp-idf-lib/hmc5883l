# esp-idf-lib/hmc5883l

[![Build examples](https://github.com/esp-idf-lib/hmc5883l/actions/workflows/build.yml/badge.svg)](https://github.com/esp-idf-lib/hmc5883l/actions/workflows/build.yml)
[![Build docs](https://github.com/esp-idf-lib/hmc5883l/actions/workflows/build-docs.yml/badge.svg)](https://github.com/esp-idf-lib/hmc5883l/actions/workflows/build-docs.yml)
[![Validation](https://github.com/esp-idf-lib/hmc5883l/actions/workflows/validate-component.yml/badge.svg)](https://github.com/esp-idf-lib/hmc5883l/actions/workflows/validate-component.yml)

Driver for the Honeywell HMC5883L three-axis magnetometer. The HMC5983 shares
the same register map and works with the same code.

* [Documentation](https://esp-idf-lib.github.io/hmc5883l/)
* [Repository](https://github.com/esp-idf-lib/hmc5883l)
* [Issues](https://github.com/esp-idf-lib/hmc5883l/issues)
* [Discussions and questions](https://github.com/esp-idf-lib/core/discussions)
* [Component page at the ESP Component Registry](https://components.espressif.com/components/esp-idf-lib/hmc5883l)

## What you get

The chip measures the magnetic field along three axes and gives you a vector in
milligauss, ready to be turned into a heading or a compass rose:

* Three gains in one call: pick a range from ±0.88 G up to ±8.1 G and the driver
  converts the raw counts for you, `0.73…4.35 mG` per count depending on the
  range.
* Continuous and single measurement modes: let the chip sample at
  0.75…220 Hz, or ask for one measurement and wait for the result.
* Averaging of 1, 2, 4 or 8 samples per output, so a noisy supply does not turn
  into jitter in the heading.
* Built-in self test through the bias modes of the chip: the datasheet
  procedure is one call away, no external coil needed.
* The same driver also drives the HMC5983, which has more samples per second
  and less noise but speaks the same protocol.

The driver keeps one I2C transaction per data read (all six output registers in
one burst), validates the chip ID on init and never spins in a busy loop while
a single measurement is running.

## Hardware

| Parameter | Value |
| --- | --- |
| Supply voltage | 2.16 … 3.6 V |
| I2C address | `0x1E`, fixed |
| I2C clock | up to 400 kHz (the chip does not support the 3.4 MHz high speed mode) |
| Field range | ±0.88 G … ±8.1 G, selected by gain |
| Resolution | 0.73 … 4.35 mG per count, tied to the gain |
| Output rate | 0.75, 1.5, 3, 7.5, 15, 30, 75 Hz; 220 Hz on the HMC5983 |
| Axes | X, Y, Z, right-handed; Z points out of the package top |

Modules usually add a 3.3 V regulator and level shifters, so check what is
between the header and the chip before powering the module from 5 V. The chip
itself is a 3.3 V part.

## Installation

```sh
idf.py add-dependency esp-idf-lib/hmc5883l
```

## Wiring

| Module pin | ESP32 |
| --- | --- |
| VCC | 3.3 V |
| GND | GND |
| SDA | any free GPIO, e.g. 21 |
| SCL | any free GPIO, e.g. 22 |

The chip needs pull-ups on both lines. Most breakout boards have them, a bare
chip does not: 4.7 kΩ to 3.3 V is the usual value. The internal pull-ups of the
ESP32 are around 45 kΩ, too weak for 400 kHz.

## Using it

```c
#include <hmc5883l.h>

hmc5883l_dev_t dev;
ESP_ERROR_CHECK(hmc5883l_init_desc(&dev, 0, GPIO_NUM_21, GPIO_NUM_22));
ESP_ERROR_CHECK(hmc5883l_init(&dev));
ESP_ERROR_CHECK(hmc5883l_set_gain(&dev, HMC5883L_GAIN_1090));

hmc5883l_data_t data;
while (1)
{
    ESP_ERROR_CHECK(hmc5883l_get_data(&dev, &data));
    printf("X %.1f mG, Y %.1f mG, Z %.1f mG\n", data.x, data.y, data.z);
    vTaskDelay(pdMS_TO_TICKS(100));
}
```

`hmc5883l_init()` reads the chip ID (`H43`), so a wiring mistake or a different
chip on the bus is reported as `ESP_ERR_NOT_FOUND` instead of a stream of
plausible-looking numbers.

## Axis order: X, Z, Y

The output registers are not in the order one would expect. The datasheet lists
them as X, Z, Y:

| Register | Content |
| --- | --- |
| `0x03`, `0x04` | X, MSB then LSB |
| `0x05`, `0x06` | Z, MSB then LSB |
| `0x07`, `0x08` | Y, MSB then LSB |

A burst read therefore returns X, Z, Y, and the datasheet's own initialization
example says to assign the three words to X, Z, Y. This is not a typo: the
silicon behaves that way, and drivers that read the six bytes as X, Y, Z end up
with Y and Z swapped. The driver handles the order for you; if you parse the
registers yourself, keep it in mind.

The HMC5843, the predecessor of this chip, really does use X, Y, Z, and the
QMC5883L clones found on cheap boards use X, Y, Z as well, with little-endian
words at `0x00`…`0x05`. Mixing those up with an HMC5883L is the usual reason a
compass points 90° off.

## Gain and field range

| Gain | Resolution | Range |
| --- | --- | --- |
| `HMC5883L_GAIN_1370` | 0.73 mG | ±0.88 G |
| `HMC5883L_GAIN_1090` | 0.92 mG | ±1.3 G, default |
| `HMC5883L_GAIN_820` | 1.22 mG | ±1.9 G |
| `HMC5883L_GAIN_660` | 1.52 mG | ±2.5 G |
| `HMC5883L_GAIN_440` | 2.27 mG | ±4.0 G |
| `HMC5883L_GAIN_390` | 2.56 mG | ±4.7 G |
| `HMC5883L_GAIN_330` | 3.03 mG | ±5.6 G |
| `HMC5883L_GAIN_230` | 4.35 mG | ±8.1 G |

The Earth's field is around 0.25…0.65 G, so the first two ranges are enough
unless the sensor sits next to a magnet, a speaker or a motor. When the field
leaves the selected range the output saturates and the datasheet's overflow
value (`-4096`) appears in the data registers.

## Continuous and single measurements

In continuous mode the chip refreshes the output registers at the selected data
rate. `hmc5883l_get_data()` just reads the last result, which is what a compass
display wants.

In single mode the chip sleeps between measurements. `hmc5883l_get_data()` then
starts a measurement, waits for the ready bit and reads the result. The timeout
is `CONFIG_HMC5883L_MEAS_TIMEOUT` (6000 µs by default), enough for the 6 ms
conversion time of the datasheet. If you need measurements back to back, use
continuous mode: starting a measurement per read costs 6 ms of waiting each
time.

`hmc5883l_data_is_ready()` and `hmc5883l_data_is_locked()` expose the two bits
of the status register when you want to poll them yourself.

## Self test

The chip can apply a positive or negative bias to all three axes, which shifts
the reading by roughly 1.16 G. The datasheet procedure is:

1. Set `HMC5883L_BIAS_POSITIVE`, read a sample.
2. Set `HMC5883L_BIAS_NEGATIVE`, read a sample.
3. Return to `HMC5883L_BIAS_NORMAL`.

The difference between the two readings should be in the range the datasheet
gives for the chosen gain (±1.16 G ± tolerances). This checks the sensor bridge,
not the whole board, but it catches a dead axis without any external equipment.

## Things worth knowing

* The HMC5883L has a `DRDY` pin, the HMC5983 does not always route it to the
  header. The driver does not configure it: polling the status bit or reading at
  the data rate is cheaper than an extra GPIO and an interrupt for a signal that
  is only needed at the maximum rate.
* The driver returns the magnetic vector, not a heading. Tilt compensation,
  hard and soft iron calibration and the magnetic declination are application
  concerns; a heading is `atan2(y, x)` with the sign conventions of your
  mounting.
* Only one device per bus at a time: the address is fixed at `0x1E`, so a second
  magnetometer needs a second bus or an I2C multiplexer.

## Example

`examples/default` configures the sensor, prints the vector twice a second and
demonstrates the continuous mode with 8× averaging and 7.5 Hz. The pins come
from `menuconfig`.

## Support

For questions and discussions about the component, please use
[Discussions](https://github.com/esp-idf-lib/core/discussions)
at [esp-idf-lib/core](https://github.com/esp-idf-lib/core).

## Contributing

Please read [CONTRIBUTING.md](https://github.com/esp-idf-lib/core/blob/main/CONTRIBUTING.md)
at [esp-idf-lib/core](https://github.com/esp-idf-lib/core).
