###Choose Meter Type

###Prepare Images

###Tuning



The behaviour of the PeppyMeter will vary depending on the particular system where it's running. Any animation is a resource hungry process. Rotating images with anti-alizing is very expensive operation on low resources machines especially when large image should be rotated. This is so resource hungry operation in Pygame that using real-time rotations with milliseconds interval was impossible on my Raspberry Pi 2. That's why I used a well-known workaround - rotate all necessary sprites in advance and then just display those sprites as a regular static images. That helped a lot but even using this approach and making just partial screen updates for some meters causes visible flashing.

On my Raspberry Pi 2 with only one mpd process running the Linear meters (bar, dash, gas) consume about 17% of the CPU time. This is pretty low consumption. It's achieved by using another work-around - masking technique. In this technique there is only one image which is exposed partially by masking diffirent parts of the image. The Circular Mono meters (blue, rainbow, royal) consume about 40% of CPU. This is mostly because to provide smooth animation there is the need to display several intermidiate sprites for each rotation degree. So for needle span which has 90 degrees the number of sprites should be 180 or even 270 (depending on the needle size). The Circular Stereo meters (vintage, grunge, compass) consume about 60% of CPU. That's because There are two times...
