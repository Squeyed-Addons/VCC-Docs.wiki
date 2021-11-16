The VCC panel is made up of three main tabs.

![](https://github.com/SqueyedGuy/VCC-Docs/blob/main/Media/Images/main%20tabs.JPG?raw=true)

The first two are very similar but Gradient has a further three sub sections.
Each tab can be accessed by using the corresponding buttons near the top of the panel.



***

# The Strength Tab

### Channel Selector
![](https://github.com/SqueyedGuy/VCC-Docs/blob/main/Media/Images/channel%20selector.JPG?raw=true)

The channel selectors represent the red, green, blue and alpha vertex colour channels, if for example the "R" button is highlighted, this means that any strength value applied will be applied to the red vertex colour channel.

### Copy

![](https://github.com/SqueyedGuy/VCC-Docs/blob/main/Media/Images/copy.JPG?raw=true)

This button opens a sub menu with four buttons labelled R, G, B and A. By then selecting one of those the average strength of the currently selected vertices from the corresponding channel will be stored in the current strength value.

### Strength

![](https://github.com/SqueyedGuy/VCC-Docs/blob/main/Media/Images/strength.JPG?raw=true)

This is the strength value that is used when applying strength values to a vertices vertex colour values.

### Apply

![](https://github.com/SqueyedGuy/VCC-Docs/blob/main/Media/Images/apply.JPG?raw=true)

This button applies the current strength value to all of the vertices of the current vertex, edge or face selection.

### Presets

![](https://github.com/SqueyedGuy/VCC-Docs/blob/main/Media/Images/presets.JPG?raw=true)

For an explanation of presets see: https://github.com/SqueyedGuy/VCC-Docs/wiki/Presets-Explained



***

# The Colour Tab

### Copy

![](https://github.com/SqueyedGuy/VCC-Docs/blob/main/Media/Images/copy.JPG?raw=true)

This sets the stored Colour value to the average colour value of the selected vertices' vertex colour value.

### Colour

![](https://github.com/SqueyedGuy/VCC-Docs/blob/main/Media/Images/colour.JPG?raw=true)

This is the colour value that is used when applying colour values to the selected vertices' vertex colour values.

### Apply

![](https://github.com/SqueyedGuy/VCC-Docs/blob/main/Media/Images/apply.JPG?raw=true)

This button applies the current colour value to all of the vertices of the current vertex, edge or face selection.

### Presets

![](https://github.com/SqueyedGuy/VCC-Docs/blob/main/Media/Images/presets.JPG?raw=true)

For an explanation of presets see: https://github.com/SqueyedGuy/VCC-Docs/wiki/Presets-Explained



***

# The Gradient Tab


## Linear Tab

### Reset

This resets all of the gradient portion of the Channel Selector material back to it's default settings.

### Use World Position

When disabled the offset values are calculated in each mesh's local space, when enabled the offset values are calculated in world space.

### Local/World Offset

### Rotation

### Scale

Scale allows you to squash or stretch your gradient. A scale of 1 is equal to 1m, 0.5 is equal to 50cm for example. The Mirror setting is not included in this calculation, in that circumstance 1 would be equal to 2m.

### Mirror

Mirror extends the usual 0 - 1 range of the gradient effect, with Mirror enabled the range should be considered as though it were -1 - 0 - 1.

## Spherical Tab

### Reset

This resets all of the gradient portion of the Channel Selector material back to it's default settings.

### Use World Position

When disabled the offset values are calculated in each mesh's local space, when enabled the offset values are calculated in world space.

### Local/World Offset

### Distance


## Normal Tab

### Reset

This resets all of the gradient portion of the Channel Selector material back to it's default settings.

### Use World Direction

When disabled the normal direction is calculated in each mesh's local space, when enabled the normal direction is calculated in world space.

### Normal Direction

### Balance


## Engine Section

### Engine

![](https://github.com/SqueyedGuy/VCC-Docs/blob/main/Media/Images/bake%20incorrect.JPG?raw=true)

While using the gradient baking feature the rendering engine must be set to Cycles. When the message in the above image appears, the baking controls will not appear below "Engine".

![](https://github.com/SqueyedGuy/VCC-Docs/blob/main/Media/Images/bake%20correct.JPG?raw=true)

### Channel Selector

These three channel selector buttons control which of the red, green and blue colour channels of the gradient will be baked into your mesh's vertex colours.

### Bake

"Bake" takes the colour values from the gradient shader and applies them to the vertices of the currently selected vertex, edges or faces. Only the red, green and blue channels are covered in this instance and also affected by the channel selector values.

### Bake Alpha

"Bake Alpha" takes the strength values from the gradient shader and applies them to the vertices of the currently selected vertex, edges or faces. Only the alpha channel is covered in this instance.



***

# Channel Viewer Section

If there is a button here labelled "Locate/Import Channel Viewer" this means that when the Blend file loaded the add-on was unable to locate the Channel Viewer material, in this case you need to click this button to import it. Once the material has been imported you'll be able to view isolated colour channels.

![](https://github.com/SqueyedGuy/VCC-Docs/blob/main/Media/Images/shading.JPG?raw=true)

IMPORTANT: To use the Channel Viewer material, you must apply it to each mesh you require, you must also set the shading in your viewport to "Material Preview".

### channel viewer

![](https://github.com/SqueyedGuy/VCC-Docs/blob/main/Media/Images/channel%20viewer.JPG?raw=true)

The five buttons in this row control which vertex colour channels are viewed through the Channel Viewer material. From left to right the options are Red, Green, Blue, Alpha and lastly a combination of red, green and blue.

### gradient viewer

![](https://github.com/SqueyedGuy/VCC-Docs/blob/main/Media/Images/gradient%20viewer.JPG?raw=true)

The "Gradient Viewer" allows you to get a preview of what the vertex colours baked from your gradient may end up looking like, though a variety of variables including mesh resolution, placement of each vertex, triangulation etc can affect your final bake.

The five buttons in this row control which gradient colour channels are viewed through the Channel Viewer material. From left to right the options are Red, Green, Blue, Alpha and lastly a combination of red, green and blue.