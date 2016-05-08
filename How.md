There are several ways to make inter-process communication. One of the easiest ways is a named pipe. This type of pipe is very similar to the anonymous pipe. The main difference is the file descriptor. That descriptor allows to get the reference to the particular named pipe. Even though the named pipe has a file descriptor it doesn't use a file system for communication. It's using memory buffer instead. This is especially useful on the platforms where file system is based on a flash memory with a finite number of the read-write cycles (e.g. Raspberry Pi). 

PeppyMeter leverages named pipes for receiving audio signal from the audio player. That requires that the audio player should be able to output signal to the named pipe. Right now PeppyMeter supports only mpd player.

<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/how.jpg|alt=how]]
</p>

The communication between PeppyMeter and player occurs over named pipes sometimes called fifo. 
Like anonymous pipes this Linux OS feature is available in all distributions including Raspbian. This 
communication mechanism doesn't need any additional library which makes PeppyMeter a simple and slim application.
The following image describes the whole functionality of the Peppy Meter.

<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/threads.png|alt=threads]]
</p>