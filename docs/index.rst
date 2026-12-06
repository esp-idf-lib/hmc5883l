hmc5883l: driver for the HMC5883L three-axis magnetometer
==========================================================

The HMC5883L measures the magnetic field along three axes and returns a vector
in milligauss, ready to be turned into a heading:

- three gains in one call: ±0.88 G up to ±8.1 G, with the conversion from raw
  counts handled by the driver;
- continuous mode at 0.75…220 Hz, or a single measurement on request;
- averaging of 1, 2, 4 or 8 samples per output, which keeps supply noise out of
  the heading;
- the datasheet self test through the bias modes, no external coil needed;
- one I2C transaction per read: all six output registers come in one burst;
- the HMC5983 works with the same code, it only adds the 220 Hz rate and has
  less noise.

Hardware
--------

.. list-table::
   :header-rows: 1

   * - Parameter
     - Value
   * - Supply voltage
     - 2.16 … 3.6 V
   * - I2C address
     - ``0x1E``, fixed, no address pins
   * - I2C clock
     - up to 400 kHz; the 3.4 MHz high speed mode is not supported
   * - Field range
     - ±0.88 G … ±8.1 G, selected by gain
   * - Resolution
     - 0.73 … 4.35 mG per count, tied to the gain
   * - Output rate
     - 0.75, 1.5, 3, 7.5, 15, 30, 75 Hz; 220 Hz on the HMC5983
   * - Axes
     - X, Y, Z, right-handed, Z out of the package top

Breakout boards usually carry a 3.3 V regulator and level shifters, so check
what sits between the header and the chip before feeding the module from 5 V.
The chip itself is a 3.3 V part.

Wiring
------

.. list-table::
   :header-rows: 1

   * - Module pin
     - ESP32
   * - ``VCC``
     - 3.3 V
   * - ``GND``
     - ``GND``
   * - ``SDA``
     - any free GPIO
   * - ``SCL``
     - any free GPIO

Both lines need pull-ups. Most modules have them; a bare chip needs 4.7 kΩ to
3.3 V. The internal pull-ups of the ESP32 are about 45 kΩ, too weak for 400 kHz.

Usage
-----

.. code-block:: c

    #include <hmc5883l.h>

    hmc5883l_dev_t dev;
    ESP_ERROR_CHECK(hmc5883l_init_desc(&dev, 0, GPIO_NUM_21, GPIO_NUM_22));
    ESP_ERROR_CHECK(hmc5883l_init(&dev));
    ESP_ERROR_CHECK(hmc5883l_set_gain(&dev, HMC5883L_GAIN_1090));

    hmc5883l_data_t data;
    ESP_ERROR_CHECK(hmc5883l_get_data(&dev, &data));
    printf("X %.1f mG, Y %.1f mG, Z %.1f mG\n", data.x, data.y, data.z);

``hmc5883l_init()`` reads the chip ID (``H43``), so a wiring mistake or another
chip on the bus is reported as ``ESP_ERR_NOT_FOUND`` instead of a stream of
plausible numbers.

Axis order: X, Z, Y
-------------------

The output registers are not in the order one would expect:

.. list-table::
   :header-rows: 1

   * - Register
     - Content
   * - ``0x03``, ``0x04``
     - X, MSB then LSB
   * - ``0x05``, ``0x06``
     - Z, MSB then LSB
   * - ``0x07``, ``0x08``
     - Y, MSB then LSB

A burst read returns X, Z, Y, and the datasheet's own initialization example
assigns the three words to X, Z, Y. This is not a typo: the silicon behaves that
way, and a driver that reads the six bytes as X, Y, Z ends up with Y and Z
swapped. The HMC5843, the predecessor, really uses X, Y, Z, and the QMC5883L
clones on cheap boards use X, Y, Z as well, little-endian at ``0x00``…``0x05``.

Gain and field range
--------------------

.. list-table::
   :header-rows: 1

   * - Gain
     - Resolution
     - Range
   * - ``HMC5883L_GAIN_1370``
     - 0.73 mG
     - ±0.88 G
   * - ``HMC5883L_GAIN_1090``
     - 0.92 mG
     - ±1.3 G, default
   * - ``HMC5883L_GAIN_820``
     - 1.22 mG
     - ±1.9 G
   * - ``HMC5883L_GAIN_660``
     - 1.52 mG
     - ±2.5 G
   * - ``HMC5883L_GAIN_440``
     - 2.27 mG
     - ±4.0 G
   * - ``HMC5883L_GAIN_390``
     - 2.56 mG
     - ±4.7 G
   * - ``HMC5883L_GAIN_330``
     - 3.03 mG
     - ±5.6 G
   * - ``HMC5883L_GAIN_230``
     - 4.35 mG
     - ±8.1 G

The Earth's field is 0.25…0.65 G, so the first two ranges are enough unless the
sensor sits next to a magnet, a speaker or a motor. Outside the selected range
the output saturates at the datasheet's overflow value.

Continuous and single measurements
----------------------------------

In continuous mode the chip refreshes the output registers at the selected data
rate and ``hmc5883l_get_data()`` returns the last result. In single mode the chip
sleeps between measurements; ``hmc5883l_get_data()`` starts a measurement, waits
for the ready bit and reads the result. The wait is bounded by
``CONFIG_HMC5883L_MEAS_TIMEOUT`` (6000 µs by default), which covers the 6 ms
conversion of the datasheet.

For back-to-back reads continuous mode is the better choice: a single
measurement costs 6 ms of waiting every time. ``hmc5883l_data_is_ready()`` and
``hmc5883l_data_is_locked()`` expose the status bits when the application wants
to poll them.

Self test
---------

The chip can bias all three axes positive or negative, shifting the reading by
about 1.16 G. Set ``HMC5883L_BIAS_POSITIVE``, read a sample, set
``HMC5883L_BIAS_NEGATIVE``, read another one, then return to
``HMC5883L_BIAS_NORMAL``. The difference between the two samples should match the
datasheet limits for the selected gain. It checks the sensor bridge, not the
whole board, but it catches a dead axis without any equipment.

Things worth knowing
--------------------

* The HMC5883L has a ``DRDY`` pin, the HMC5983 does not always route it to the
  header. The driver does not configure it: polling the status bit costs nothing
  and saves a GPIO.
* The driver returns the magnetic vector, not a heading. Tilt compensation, hard
  and soft iron calibration and the magnetic declination belong to the
  application; a heading is ``atan2(y, x)`` with the sign conventions of the
  mounting.
* The address is fixed, so a second magnetometer needs a second bus or an I2C
  multiplexer.

Example
-------

``examples/default`` configures the sensor, prints the vector twice a second and
uses continuous mode with 8× averaging at 7.5 Hz. The pins come from
``menuconfig``.

.. doxygenfile:: hmc5883l.h
