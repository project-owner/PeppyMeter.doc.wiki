**PeppyMeter** can output VU Meter signal to the following devices:

* [Display. Graphical Interface.](https://github.com/project-owner/PeppyMeter.doc/wiki/Display)
* [Serial VU Meter](https://github.com/project-owner/PeppyMeter.doc/wiki/Serial-VU-Meter)
* [I2C VU Meter](https://github.com/project-owner/PeppyMeter.doc/wiki/I2C-VU-Meter)
* [PWM VU Meter](https://github.com/project-owner/PeppyMeter.doc/wiki/PWM-VU-Meter)
* [Web Server](https://github.com/project-owner/PeppyMeter.doc/wiki/Web-Server)

To enable output to these devices the corresponding property should be specified in the configuration file **config.txt**:
```
output.display = True
output.serial = False
output.i2c = False
output.pwm = False
output.http = False
```
All properties can be set to **True** at the same time. In this case **PeppyMeter** will output signal to all enabled devices.

[<<Previous](https://github.com/project-owner/PeppyMeter.doc/wiki/Inputs) | [Next>>](https://github.com/project-owner/PeppyMeter.doc/wiki/Display)