Different audio players can serve as data sources for PeppyMeter. In this case audio player should send PCM audio signal to one end of the fifo/named pipe and PeppyMeter will read it from another end. Three different audio players were tested with PeppyMeter:

- [mpd](https://github.com/project-owner/PeppyMeter.doc/wiki/mpd)
- [mplayer](https://github.com/project-owner/PeppyMeter.doc/wiki/mplayer)
- [vlc](https://github.com/project-owner/PeppyMeter.doc/wiki/vlc)

If you are using **HiFiBerry Amp+** amplifier with one of these audio players then the maximum system volume level can be defined by using **amixer** command. For example to set maximum system level 70%:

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

The following table shows **PeppyMeter** features available for different audio players.

| Feature   | mpd   | mplayer  | vlc   |
|:----------|:-----|:--------|:------|
| Configuration File | mpd.conf | .asoundrc | .asoundrc |
| Start Order | Any  | PeppyMeter, mplayer | PeppyMeter, vlc |
| PeppyMeter Volume Level  | No dependency | Depends on **mplayer** volume lavel | Depends on **vlc** volume lavel |
| Volume correction * | 2.5   | 35.0   | 4.0  |

*Volume correction value can be defined in configuration file **config.txt** using properties **adjust.mpd**, **adjust.mplayer** and **adjust.vlc**.

[<<Previous](https://github.com/project-owner/PeppyMeter.doc/wiki/Default-Meters) | [Next>>](https://github.com/project-owner/PeppyMeter.doc/wiki/mpd)
