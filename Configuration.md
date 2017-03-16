In order to make Audio Player and PeppyMeter work together the following steps should be done:

1. **Create Named Pipe**.
2. **Configure Audio Player**.
3. **Configure PeppyMeter**.

### Create Named Pipe
The named pipe should be created by running the following commands in the terminal:
```
> mkfifo /home/pi/mpd.fifo
> chmod 666 /home/pi/mpd.fifo
```
The folder and fifo name can be different. Just make sure that if you use different name you should define that name in two other places:

1. Player configuration file (mpd.conf in case of mpd player)
2. PeppyMeter configuration file meters.txt (property 'pipe.name')

To make sure that fifo was created successfully run the following command in the terminal:
```
> ls -l /home/pi/mpd.fifo
```
If the fifo was successfully created you should see the following output:
```
prw-r--r-- 1 pi pi 0 May  8 16:38 /home/pi/mpd.fifo
```
The character 'p' indicates that this is not the regular file but the named pipe. If the fifo was not created the following message will be displayed:
```
ls: cannot access /home/pi/mpd.fifo: No such file or directory
```

### Configure Audio Player
In order to make mpd player output PCM data to fifo the following section should be added to the mpd.conf file:
```
audio_output {
  type   "fifo"
  name   "fifo"
  path   "/home/pi/mpd.fifo"
  format "44100:16:2"
}
```
The 'path' property should be the same as fifo created in the previous step. The 'format' section ensures that player will place uniform PCM data in fifo even if the input audio signal is in different format.

### Configure PeppyMeter
PeppyMeter functionality can be modified by changing properties in the configuration file - meters.txt. 
This file is located in PeppyMeter root folder. It has three major sections:

1. **Current**. The properties in this section define the current meter and random meter update interval. Can be modified by user.
2. **Data Source**. The properties in this section define the data source settings. Can be modified by user.
3. **Meters**. These sections specify properties for default meters. They should not be changed by user. The content of these sections will be described in the [Default Meters](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters) chapter.

#### Current.

Here are the default properties in the current section:
```
[current]
meter = random
random.refresh.interval = 30
```
The 'meter' property defines the current meter name. Only this meter will be displayed in UI. The name can be one of the following:
* bar
* blue
* vintage
* dash
* rainbow
* gas
* grunge
* royal
* compass
* random

The name of any user-defined meter can be defined here as well.

The 'random' meter is the default one. This meter periodically replaces current meter. 
The time interval when random meter replaces the current one is defined in the property 
'random.refresh.interval'. This value should be defined in seconds. The default value is 30 seconds.

You can see how each default meter looks like in in the [Default Meters](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters) chapter

#### Data Source.

The data source section of the configuration file has the following properties:
```
[data.source]
type = pipe
polling.interval = 0.01
constant.current = 50.0
level.min = 0
level.max = 100.0
pipe.name = /home/pi/mpd.fifo
pipe.size = 4096
```
The first property '**type**' defines the data source type. There are 6 different data source types:

1. **pipe** - named pipe/fifo data source. This is the default data source. The name and size of the pipe can be defined using another properties in this section: **pipe.name** and **pipe.size**
2. **constant** - provides the fixed volume value which can be defined in another property of this section - **constant.current**. This data source is very useful for meters' calibration/tuning. There is no need to switch on audio player in this case. The data will be generated internally.
3. **noise** - generates random volume values. This data source is useful for checking the behavior of the user-defined meters.
4. **saw** - generates volume values as the saw waveform.
5. **triangle** - generates volume values distributed over time in a form of triangle.
6. **sine** - generates signal in a form of sine waveform. It can be used for testing purposes. 

<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/ds.png|alt=ds]]
</p>

The property **polling.interval** defines how often PeppyMeter retrieves data from the named pipe. The default value is 10 milliseconds. This is pretty reasonable value and probably should never be changed.

Using the **constant.current** property user can define the constant volume level which doesn't change over time. This is very useful for meter adjusting during custom meter development. For example to adjust boundary meter needle positions such values as 0 and 100 can be specified and then corresponding start and stop angles could be defined for that meter.

The properties **level.min** and **level.max** define the minimum and maximum boundaries for testing signal. For example if data source type **sine** was selected and boundaries 20 and 80 were specified then the sine signal will change only in these boundaries.

The properties in the sections '**current**' and '**data.source**' are the only ones which might be updated by the user. The remaining sections define the default meter configuration and should not be changed. Their structure and meaning of each property will be described in [Adding Your Own Meter](https://github.com/project-owner/PeppyMeter.doc/wiki/Adding%20Your%20Own%20Meter) chapter.

[<<Previous](https://github.com/project-owner/PeppyMeter.doc/wiki/Installation) | [Next>>](https://github.com/project-owner/PeppyMeter.doc/wiki/Meter-Anatomy)