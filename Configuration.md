In order to make Audio Player and PeppyMeter work together the following steps should be done:

1. **Create named pipe**.
2. **Configure peppyalsa plugin**.
3. **Configure Audio Player**.
4. **Configure PeppyMeter**.

### Create named pipe
To create the named pipe run the following command in the folder /home/pi:
```
mkfifo myfifo
```

### Configure peppyalsa plugin
The details about peppyalsa plugin configuration can be found on its [wiki pages](https://github.com/project-owner/peppyalsa.doc/wiki/Configuration)

### Configure Audio Player
The **peppyalsa** plugin should be specified as output device for the audio player. Here is the example for **aplay** player:
```
aplay -D peppyalsa audio_file.wav
```

### Configure PeppyMeter
PeppyMeter functionality can be modified by changing properties in the configuration file - config.txt. 
This file is located in PeppyMeter root folder. It has the following sections:

1. **Current**. The properties in this section define the current meter and random meter update interval. Can be modified by user.
2. **SDL Environment**. These properties define SDL environment variables.
3. **Serial** interface configuration parameters.
4. **I2C** configuration parameters.
5. **PWM** configuration parameters.
6. **HTTP** source parameters.
7. **Web Server** parameters.
8. **Data Source**. The properties in this section define the data source settings.

#### Current.

Here are the default properties in the current section:
```
[current]
meter = random
random.meter.interval = 20
base.folder =
meter.folder = 480x320
screen.width =
screen.height =
exit.on.touch = False
stop.display.on.touch = False
output.display = True
output.serial = False
output.i2c = False
output.pwm = False
output.http = False
use.logging = False
use.cache = True
cache.size = 20
frame.rate = 30
```
The 'meter' property defines the current meter name. Only this meter will be displayed in UI. For the 'small', 'medium' and 'large' meter size the name can be one of the following:
* bar
* black-white
* blue
* blue-2
* compass
* dash
* emerald
* gas
* gold
* grunge
* orange
* rainbow
* red
* royal
* tube
* vintage
* white-red
* vertical-linear
* vertical-circular
* big-bang
* ring
* random

For the 'wide' group the name can be one of these:
* black-white
* blue-2
* emerald
* gold
* orange
* red
* tube
* white-red
* random

The name of any user-defined meter can be defined here as well. In this case the PeppyMeter will use files from the folder with the same name.

The 'random' meter is the default one. This meter periodically replaces current meter. 
The time interval when random meter replaces the current one is defined in the property 
'random.refresh.interval'. This value should be defined in seconds. The default value is 20 seconds.

The meters to display can be also specified as a comma separated names. For example:
```
[current]
meter = blue, vintage
```
In this case only the specified meters will be displayed. The meters will be displayed in the defined order.

The property 'base.folder' defines the the base folder name where all meters have been stored.

The property 'meter.folder' defines the meter folder name which will be used. There is a naming convention for the meter folder names:
* The meter folder name should start from the meter reolution e.g. 480x320
* Any arbitrary text can be added after the resolution part.

Here are the meter folder name examples:
* 480x320
* 480x320new_version
* 480x320-new-version

You can see how each default meter looks like in the [Default Meters](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters) chapter

If the property **exit.on.touch** is **True** the touch on screen or mouse click will cause exit from the PeppyMeter.

The properties **screen.width** and **screen.height** can be used to embed PeppyMeter into larger screens.

#### Data Source.

The data source section of the configuration file has the following properties:
```
[data.source]
type = pipe
polling.interval = 0.033
pipe.name = /home/pi/myfifo
volume.constant = 80.0
volume.min = 0.0
volume.max = 100.0
volume.max.in.pipe = 100.0
volume.gain.db = 0
volume.gain.db.source =
volume.text.source =
text.source =
volume.curve = 0
step = 6
mono.algorithm = average
stereo.algorithm = new
smooth.buffer.size = 4
```
The first property '**type**' defines the data source type. There are seven different data source types:

1. **pipe** - named pipe/fifo data source. The name of the pipe can be defined using property **pipe.name**.
2. **constant** - provides the fixed volume value which can be defined in another property of this section - **constant.current**. This data source is very useful for meters' calibration/tuning. There is no need to switch on audio player in this case. The data will be generated internally.
3. **noise** - generates random volume values. This is the default data source. This data source is useful for checking the behavior of the user-defined meters.
4. **saw** - generates volume values as the saw waveform.
5. **triangle** - generates volume values distributed over time in a form of triangle.
6. **sine** - generates signal in a form of sine waveform. It can be used for testing purposes. 
7. **http** - get volume data from HTTP requests sent to the Tornado web server started by PeppyMeter.

<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/ds.png|alt=ds]]
</p>

The property **polling.interval** defines how often PeppyMeter retrieves data from the named pipe. The default value is 33 milliseconds. This is pretty reasonable value and probably should never be changed. It's calculated assuming that the frame rate is 30 fps. There is no sense to get the data more often than each frame is displayed in UI.

Using the **volume.constant** property user can define the constant volume level which doesn't change over time. This is very useful for meter adjusting during custom meter development. For example to adjust boundary meter needle positions such values as 0 and 100 can be specified and then corresponding start and stop angles could be defined for that meter.

The properties **volume.min** and **volume.max** define the minimum and maximum boundaries for testing signal. For example if data source type **sine** was selected and boundaries 20 and 80 were specified then the sine signal will change only in these boundaries.

The property **volume.gain.db** defines a fixed gain in decibels applied to the signal levels from the data source. It changes the meter deflection only, not the audio output. Positive values increase the deflection, which is useful for quiet or ReplayGain-normalized material, negative values decrease it. Any float value can be specified. The default value is 0 which leaves the levels unchanged. Levels exceeding the meter maximum are clamped, so the needle stays at the full scale position.

The property **volume.gain.db.source** defines the path to a file containing a gain value in decibels. This value is re-read on each polling interval and applied in addition to volume.gain.db, so it can change while PeppyMeter is running. This allows an external application to make the meter follow the current volume level, for example when the volume is applied by the DAC hardware and the levels in the pipe don't reflect it. The default value is empty which disables this feature and keeps existing configuration files working unchanged.

The file defined in the property **volume.gain.db.source** is a plain text file containing a single decimal number, for example -6.0, using the same scale as **volume.gain.db**. PeppyMeter only reads it, the providing application overwrites it when the value changes. If the file is missing, empty or cannot be parsed the value 0 is used. **To avoid wearing out the flash memory of an SD card, the application should write only when the value actually changes, and the file should be placed in a tmpfs such as /tmp or /run.**

The property **volume.curve** defines a logarithmic response curve applied to the signal levels from the data source, after the gain defined by **volume.gain.db** and **volume.gain.db.source**. The data source provides linear levels, so quiet passages hardly move the meter: a signal at -20 dB gives only 10% of the meter deflection. The curve makes the meter more sensitive to low levels while the minimum and maximum positions stay the same. The default value is 0, which keeps the levels linear. Higher values give more deflection to quiet signals, for example a signal at -20 dB gives about 28% deflection with the value 9, 40% with 30 and 52% with 100. The part of the scale given to the loud passages is reduced accordingly. Values between 10 and 30 are a good starting point.

The properties **volume.text.source** and **text.source** define the paths to two files, each containing a value displayed as text over the meter: **volume.text.source** is meant for the volume level of the audio player, **text.source** for any string such as "Artist - Track". A value is only shown by meters which define its position (see [Meter Anatomy](https://github.com/project-owner/PeppyMeter.doc/wiki/Meter%20Anatomy)). Each file is a plain text file containing a single value: a number such as 35, or a text such as -- for mute or the name of the current track. PeppyMeter only reads it, the providing application overwrites it when the value changes. If the optional Python package watchdog is installed, the files are re-read on file system events, otherwise PeppyMeter checks the file modification time on each frame and re-reads a file only when it changes. If a file is missing or empty nothing is displayed. The default value of both properties is empty which disables the feature and keeps existing configuration files working unchanged. As for **volume.gain.db.source**, the application should write only when the value actually changes, and the files should be placed in a **tmpfs** such as **/tmp** or **/run**.

The property **smooth.buffer.size** can be used to increase/decrease the animation smoothness. The default value is 4. Increasing the value will increase the animation smoothness and vice versa.

[<<Previous](https://github.com/project-owner/PeppyMeter.doc/wiki/Installation) | [Next>>](https://github.com/project-owner/PeppyMeter.doc/wiki/Meter-Anatomy)