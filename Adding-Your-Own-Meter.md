Users can also add their own meters to PeppyMeter. The ['**Meter Anatomy**'](https://github.com/project-owner/PeppyMeter.doc/wiki/Meter%20Anatomy) chapter shows how meters are constructed and which configuration settings are responsible for the particular part of the meter. It's highly recommended to read that chapter before making any custom meter.

The following three tasks should be completed in order to create custom meter:

1. **Choose Meter Type**.
2. **Prepare Images**.
3. **Tuning**.

###Choose Meter Type
The first step is to decide which meter you'd like to add to PeppyMeter. All meter types were described in the corresponding [chapter](https://github.com/project-owner/PeppyMeter.doc/wiki/Meter%20Anatomy#meter-type).

###Prepare Images
Next step is to prepare all necessary images. This step usually takes the most time. All images should be placed in the '**images**' folder. The meter resolution is 480*320 pixels. It's hard-coded in the program.

It's highly recommended to analyze the images for one of the default meters before creating your own. The indicator and foreground images have transparent and semi-transparent areas. The foreground image is optional. Some meters don't use it.

###Tuning

