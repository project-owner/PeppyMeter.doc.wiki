There are several ways to make inter-process communication. One of the easiest ways is a named pipe. This type of pipe is very similar to the anonymous pipe. The main difference is the file descriptor. That descriptor allows to get the reference to the particular named pipe. Even though the named pipe has a file descriptor it doesn't use a file system for communication. It's using memory buffer instead. This is especially useful on the platforms where file system is based on a flash memory with a finite number of the read-write cycles (e.g. Raspberry Pi). 

PeppyMeter leverages named pipes for receiving audio signal from the audio player. The communication over named pipe doesn't need any additional library. That makes PeppyMeter a simple and slim application. There are two ways to make media players (e.g. MPD, VLC or MPLAYER) to output signal to a named pipe/fifo. Each method will be described in the Configuration chapter.
1. Player's native pipe support. MPD player is the example of the player which provides fifo support out-of-the-box.
2. ALSA File plugin. Using this plugin and specifying pipe name instead of file name it's possible to redirect media players output to the specified pipe.

<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/how.jpg|alt=how]]
</p>

The image below shows the data flow in PeppyMeter.

<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/threads.png|alt=threads]]
</p>

There is a separate thread in PeppyMeter which retrieves PCM data from the named pipe, splits it into two channels and places data for each channel into the dedicated queue. On the other end of each channel queue animation thread picks up that data and feeds UI with new volume level. PeppyMeter converts the raw PCM values provided by the software player into the float value in range 0-100.

Three different algorithms can be specified in the configuration file to convert PCM data into volume level:

1. **New**. This is default algorithm specified in the configuration file. It defines volume level by scaling received PCM signal value into volume level in range 0-100. In this case meter behaves as Peak-to-Peak-Meter.
2. **Logarithm**. This algorithm is using the following formula to convert PCM data into volume level in logarithmic scale: **20*log10(N/P)**, where **P** - previous PCM value, **N** - new PCM value.
3. **Average**. This algorithm calculates volume level as average between previous and new values: **(P + N)/2**

There are also two algorithms used to convert stereo signal volume levels to mono volume level.

1. **Average**. This is default algorithm. It creates the value by calculating average between two channels: **(L + R)/2**, where **L**- PCM value of the left channel, **R** - PCM value of the right channel.
2. **Maximum**. To create mono volume level this algorithm picks up the maximum value between the left and right channels.

[<<Previous](https://github.com/project-owner/PeppyMeter.doc/wiki/Home) | [Next>>](https://github.com/project-owner/PeppyMeter.doc/wiki/Installation)