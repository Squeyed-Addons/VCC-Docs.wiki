Here is an explanation of VCC's preset system, this applies to both Strength and Colour Presets.

As shown in the images below the strength and colour preset popups are essentially the same.

![](https://github.com/Squeyed-Addons/VCC-Docs/blob/main/Media/Images/preset%20strength%20and%20colour.jpg?raw=true)

This explanation will cover just colour presets as they are functionally interchangeable.

## Preset Storage

Presets are all stored in one JSON file, they are independant from your individual blend files so any changes made to them in one project will persist across all projects. By default the preset file will be stored in the root folder of your Blender installation, I would strongly advise you to set a custom location in the add-on preferences, somewhere outside of your Blender installation to make it easier to back it up and to avoid overwriting it.

## **IMPORTANT**

This add-on checks in either the default or your custom location for your preset file each time a scene is loaded. If it's not detected it will create a new one. If you disable/uninstall this add-on followed by re-enabling/reinstalling/updating this add-on without re-loading your blend file, you risk overwriting your previously created preset file. This occurs because the add-on has missed it's chance to find the file when activated in an already loaded scene, then when you make any change to the new blank presets it will overwrite the old file. Please be careful to occassionally backup your presets and always re-load your scene if you've done any of the previously mentioned steps before making changes to your presets.

# The Preset Popup

After selecting the Presets button you will be presented with a menu like this, though it will be empty on first use:

![](https://github.com/Squeyed-Addons/VCC-Docs/blob/main/Media/Images/preset%20colour%20main.jpg?raw=true)

## Show Favourites

![](https://github.com/Squeyed-Addons/VCC-Docs/blob/main/Media/Images/preset%20icon%20heart.jpg?raw=true)

When selected the only presets in the list will be those that have been set as favourites. This allows you to reduce a longer list of presets down to a smaller, managable and more pertinently useful selection.

##