### Introduction
**PeppyMeter** is a software VU Meter written in Python. It was originally developed as the new 'VU Meter' screensaver 
for [Peppy Player](https://github.com/project-owner/Peppy.doc/wiki). With minor modifications it became a stand-alone application. PeppyMeter gets audio data from media players (e.g. mpd) via fifo and displays current volume level in a Graphical User Interface in a form of traditional VU Meter.

<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/meters.jpg|alt=meters]]
</p>

### Key Features
Here are the key features of the program:
- Written in Python.
- Pygame library leveraged for UI purposes.
- UI is avaiable in two fixed resolutions 480x320 and 320x240 pixels.
- The input for the program is the PCM signal from the named pipe. That signal can be provided by media player which is capable either to output PCM signal to the fifo/named pipe directly (e.g. mpd) or through ALSA File plugin.
- Supplies 9 default meters out of the box.
- Allows to add your own meters.
- Open-source. All source files are available on [Github](https://github.com/project-owner/PeppyMeter).
- Provides different algorithms for processing PCM data.
- Several data sources are available for testing and tuning.

[Next>>](https://github.com/project-owner/PeppyMeter.doc/wiki/How-It-works)