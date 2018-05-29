On **Raspberry Pi 3** computer with only one mpd process running the Linear meters ([bar](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#bar), [dash](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#dash), [gas](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#gas)) consume about **14%** of the CPU time. This is pretty low consumption. It's achieved by using masking technique. In this technique there is only one indicator image which is exposed partially by masking different parts of the image.

<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/p-3.jpg|alt=p3]]
</p>

The Circular Mono meters ([blue](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#blue), [rainbow](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#rainbow), [royal](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#royal)) consume about **20%** of CPU. This is because the needle cannot jump to the new volume position immediately. It should travel from one position to another through all intermediate steps. To provide smooth movement additional sprites should be created between degrees. So for needle span which has 90 degrees the number of sprites should be either 180 or even 270 (depending on the needle size). 

<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/p-2.jpg|alt=p2]]
</p>

The Circular Stereo meters ([vintage](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#vintage), [grunge](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#grunge), [compass](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#compass)) consume about **40%** of CPU. That's because UI update area is two times bigger comparing to the circular mono meter.

<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/p-1.jpg|alt=p1]]
</p>

The CPU consumption of the circular meters can be changed by adjusting such configuration parameters as '**ui.refresh.period**' and '**steps.per.degree**'.

[<<Previous](https://github.com/project-owner/PeppyMeter.doc/wiki/Start-&-Stop)