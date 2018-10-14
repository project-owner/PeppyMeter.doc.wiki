Different audio players can serve as data sources for PeppyMeter. They should use **peppyalsa** plugin as output device.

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

[<<Previous](https://github.com/project-owner/PeppyMeter.doc/wiki/Default-Meters) | [Next>>](https://github.com/project-owner/PeppyMeter.doc/wiki/Outputs)
