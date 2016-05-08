The following configuration steps should be done in order to make three parts: fifo, player and PeppyMeter work together.

###Named Pipe/Fifo
The named pipe should be created by running the following command in terminal:
```
> mkfifo /tmp/mpd.fifo
```
The folder and fifo name can be different. Just make sure that if you use different name you should define that name in two other places:

1. Player configuration file (mpd.conf in case of mpd player)
2. PeppyMeter configuration file meters.txt (property 'pipe.name')

###Player
In order to make mpd player output PCM data to fifo the following section should be added to the mpd.conf file:
```
audio_output {
  type   "fifo"
  name   "fifo"
  path   "/tmp/mpd.fifo"
  format "44100:16:2"
}
```
The 'path' property should be the same as fifo created in the previous step. The 'format' section ensures that player will place uniform PCM data in fifo even if the input audio signal is in different format.

###PeppyMeter
PeppyMeter functionality can be modified by changing settings in the configuration file - meters.txt. 
This file is located in PeppyMeter root folder. It has three major sections:

1. Current
2. Data Source
3. Meters

####Current Section.

Here are the default properties in the current section:
```
[current]
meter = random
random.refresh.interval = 30
```
The 'meter' property defines the current meter name. Only this meter will be displayed in UI. The name can be one of the following:
bar
blue
vintage
dash
rainbow
gas
grunge
royal
compass
random
All these meters were described in the section Default Meters.
The name of any user-defined meter can be defined here as well.

The 'random' meter is the default one. This meter periodically replaces current meter. 
The time interval when random meter replaces the current one is defined in the property 
'random.refresh.interval'. This value should be defined in seconds. The default value is 30 seconds.

You can see how each default meter looks like in the next section.

####Data Source.

The data source section of the configuration file has the following properties:
```
[data.source]
type = pipe
polling.interval = 0.01
constant.current = 50.0
level.min = 0
level.max = 100.0
pipe.name = /tmp/mpd.fifo
pipe.size = 4096
```
The first property 'type' defines the data source type. There are 5 different data source types:

1. pipe - named pipe/fifo data source. This is default data source. The name and size of the data type can be defined using another properties: pipe.name and pipe.size
2. constant - provides the fixed volume value which can be defined in another property - constant.current. This data source is very useful for meters' calibrating/tuning. There is no need to switch on audio player in this case. The data will come from the internal generator.
3. noise - generates random volume values. This data source is useful for checking the behaviour of the user-defined meters.
4. sine - generates signal in a form of sine waveform. It can be used for testing purposes. 
5. triangle - generates volume values distributed over time in a form of triangle.

<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/ds.png|alt=ds]]
</p>

The property polling.interval defines how often PeppyMeter retrieves data from the named pipe. The default value is 10 milliseconds. This is pretty reasonable value and probably should never be changed.

Using the constant.current property user can define the constant volume level which doesn't change over time. This is very useful for meter adjusting during custom meter development. For example to adjust boundary meter needle positions such values as 0 and 100 can be specified and then corresponding start and stop angles could be defined for that meter.

Min and max properties define the volume level range for such ....
The properties in the previous two sections 'current' and 'data.source' are the only ones which might be updated by the user. The remaining sections define the default meter configuration and should not be changed. Their structure and meaning of each property will be described in the chapter dedicated to adding user-defined meters.

