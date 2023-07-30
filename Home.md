### Introduction
**PeppyMeter** is a software VU Meter written in Python. It was originally developed as the new 'VU Meter' screensaver 
for [Peppy Player](https://github.com/project-owner/Peppy.doc/wiki). With minor modifications it became a stand-alone application. PeppyMeter receives volume data from media players (e.g. vlc) via named pipe and displays the volume level in a Graphical User Interface in a form of traditional VU Meter.

<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/meters.jpg|alt=meters]]
</p>

<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/meters-2.jpg|alt=meters-2]]
</p>

<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/meters-5.jpg|alt=meters-5]]
</p>

<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/meters-6.jpg|alt=meters-6]]
</p>

<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/meters-3.jpg|alt=meters-3]]
</p>

<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/meters-4.jpg|alt=meters-4]]
</p>

### Key Features
Here are the key features of the program:
- Written in Python.
- Pygame library leveraged for UI purposes.
- UI is available in four resolutions 320x240, 480x320, 800x480 and 1280x400 pixels.
- The input for the program is the data from the named pipe. That signal should be provided by the [peppyalsa](https://github.com/project-owner/peppyalsa.doc/wiki) plugin.
- Supplies 21 default meters for the resolutions 320x240, 480x320 and 800x480.
- Supplies 8 default meters for the resolution 1280x400.
- Allows to add your own meters.
- Open-source. All source files are available on [Github](https://github.com/project-owner/PeppyMeter).
- Several data sources are available for testing and tuning.
- Provides five output types: Display, Serial, I2C, PWM and HTTP.

[Next>>](https://github.com/project-owner/PeppyMeter.doc/wiki/How-It-works)