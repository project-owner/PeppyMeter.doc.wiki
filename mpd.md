In order to make mpd player output PCM data to fifo the following section should be added to the mpd.conf file:

```
audio_output {
  type   "fifo"
  name   "fifo"
  path   "/home/pi/mpd.fifo"
  format "44100:16:2"
}
```

The **path** property should point to the existing **fifo** which can be created using the following command:

```
> mkfifo /home/pi/mpd.fifo
> chmod 666 /home/pi/mpd.fifo
```

The **format** property ensures that player will send uniform PCM data to the **fifo** even if the input audio signal is in different format.

After starting **mpd** player it will send audio data to the sound card and to the **fifo/pipe** at the same time. In case of **mpd** player the signal in pipe doesn't depend on player's volume level. **mpd** player and PeppyMeter can be started in any order.

If you are using **HiFiBerry Amp+** amplifier the maximum system volume level can be defined by using **amixer** command. For example to set maximum system level 70%:

```
amixer sset Master 70%
```

If you are using **HiFiBerry Amp2** amplifier the maximum system volume level can be defined by using **alsamixer** command. For example to set maximum system level 50% start alsamixer:
```
alsamixer
```
and define 50% for the Digital volume using arrow up/down keys on the keyboard:
<p align="left">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/am50.png|50]]
</p>

[<<Previous](https://github.com/project-owner/PeppyMeter.doc/wiki/Inputs) | [Next>>](https://github.com/project-owner/PeppyMeter.doc/wiki/mplayer)