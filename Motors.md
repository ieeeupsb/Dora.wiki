Nominal Voltage: 12V

Power Draw (when powered at 12V):
* `150mA` @ no-load
* `4,1A` @ Stall

Characterization:
* 1 kHz
  * `17,25` Ohm
  * `1,211` mH
* 120 kHz
  * `19,86` Ohm

## Driver: [DRV8872](https://www.ti.com/lit/ds/symlink/drv8872.pdf)

* `IN1`: PWM pin
* `IN2`: PWM pin
* `SENSE`: Connect to ADC to measure output motor current. Range: 0-0,35V
* `nFAULT`: Connect to GPIO with pull-up resistor enabled.

The Rsense resistor selected (0,18 Ohm) is there to limit the motor current to **~2A**

Refer to the datasheet for design considerations and other subjects