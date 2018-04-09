**PeppyMeter** can output audio signal received from **fifo/pipe** to the following devices:

* [Display](https://github.com/project-owner/PeppyMeter.doc/wiki/Display)
* [Serial Device](https://github.com/project-owner/PeppyMeter.doc/wiki/Serial-Device)
* [I2C Device](https://github.com/project-owner/PeppyMeter.doc/wiki/I2C-Device)

To enable output to these devices the corresponding property should be specified in the configuration file **config.txt**:
```
output.display = True
output.serial = False
output.i2c = False
```
All properties can be set to **True** at the same time. In this case **PeppyMeter** will output signal to all enabled devices.

[<<Previous](https://github.com/project-owner/PeppyMeter.doc/wiki/vlc) | [Next>>](https://github.com/project-owner/PeppyMeter.doc/wiki/Display)