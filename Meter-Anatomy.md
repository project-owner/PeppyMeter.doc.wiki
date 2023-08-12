### Meter Type
All meters in PeppyMeter can be divided by their functionality into the following types:
- **Linear Stereo**. The meters in this group ([bar](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#bar), [dash](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#dash), [gas](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#gas)) show volume level for stereo signal using the linear scale.
- **Circular Mono**. The meters in this group ([blue](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#blue), [rainbow](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#rainbow), [royal](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#royal)) merge stereo signal into mono signal and show volume level using the circular scale.
- **Circular Stereo**. The meters in this group ([vintage](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#vintage), [grunge](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#grunge), [compass](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#compass)) display volume level using the circular scale for each channel.

### Linear Meters
Let's use '[**bar**](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#bar)' meter to demonstrate the configuration settings of the linear meters. Here is the excerpt from the configuration file **meters.txt** showing the properties of the '**bar**' meter:
```
[bar]
meter.type = linear
channels = 2
ui.refresh.period = 0.033
bgr.filename = bar-bgr.png
indicator.filename = bar-indicator.png
left.x = 130
left.y = 113
right.x = 130
right.y = 178       
position.regular = 11
position.overload = 3
step.width.regular = 19
step.width.overload = 25
meter.x = 0
meter.y = 0
screen.bgr =
```
The property '**meter.type**' can be either **linear** or **circular**. 

The '**channels**' property equals to 2 for stereo signal and 1 for mono.

'**ui.refresh.period**' property defines how often animation thread checks the channel queue for new data. It will update UI only if new value differs from the previous one.

The filename properties define the filenames for images used in the meter. The foreground image is optional. The following image shows how image layers are combined to display the linear meter.
<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/linear-layers.jpg|alt=linear-layers]]
</p>

The following image explains the meaning of the coordinate and size properties:
<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/linear.jpg|alt=linear]]
</p>

The optional **direction** property defines an indicator movement direction. The direction **left-right** will be used by default if the **direction** property was not defined. The following image illustrates all supported directions:
<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/direction.jpg|alt=directions]]
</p>

The optional properties **flip.left.x** and **flip.right.x** can be used to flip left and right indicator images respectively:
<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/flip.jpg|alt=flip]]
</p>

The property **indicator.type** can be used for a single linear indicator types. **single** is the only supported type at the moment:
<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/type-single.jpg|alt=type-single]]
</p>

When a meter is used as a part of a larger screen then such properties as **meter.x** and **meter.y** should be used to place a meter in a specific location. The property **screen.bgr** defines a background image of a larger screen:
<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/meter-xy.jpg|alt=meter-xy]]
</p>

### Circular Meters
Let's use '[**vintage**](https://github.com/project-owner/PeppyMeter.doc/wiki/Default%20Meters#vintage)' meter to demonstrate the configuration settings of the circular meters. Here is the excerpt from the configuration file **meters.txt** showing the properties of the '**vintage**' meter:
```
[vintage]
meter.type = circular
channels = 2
ui.refresh.period = 0.033
bgr.filename = vintage-bgr.png
fgr.filename = vintage-fgr.png
indicator.filename = vintage-needle.png
steps.per.degree = 2
start.angle = 45
stop.angle = -45
distance = 54
left.origin.x = 129
left.origin.y = 217
right.origin.x = 349
right.origin.y = 217
meter.x = 0
meter.y = 0
screen.bgr =
```
Such properties as '**meter.type**', '**channels**', '**ui.refresh.period**' and '**filename**' have the same meaning as corresponding properties for the linear meters. The image below shows how image layers are combined to display the circular meter.
<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/circular-layers.jpg|alt=circular-layers]]
</p>
Next images show the meaning of the coordinate and size properties for circular meters:
<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/circular.jpg|alt=circular]]
</p>

Rotating images with anti-aliasing is very expensive operation on low resources machines especially when large image should be rotated. This is so resource hungry operation in Pygame that using real-time rotations with milliseconds interval was problematic on Raspberry Pi 2. That's why a well-known workaround was in use. All necessary sprites are rotated in advance and then displayed as static images.
<p align="center">
[[https://github.com/project-owner/PeppyMeter.doc/blob/master/images/angles.png|alt=angles]]
</p>

[<<Previous](https://github.com/project-owner/PeppyMeter.doc/wiki/Configuration) | [Next>>](https://github.com/project-owner/PeppyMeter.doc/wiki/Default-Meters)