commands:
- list - list local plugins / resources
- search - search manifest repo
- install / add
  - when installing something that already is installed. say it's already installed and return true/success
  - when forcing reinstall, check if there is a default plugin. if there is, do we uninstall the default one?
- uninstall / remove

plugin commands
- enable
- disable

optional commands
- help: launch docs url
- launch / run / open / show

## blender
- install scripts & modules to `C:\Users\hanne\AppData\Roaming\Blender Foundation\Blender\3.2\scripts` `bpy.utils.script_path_user()`
- install addons to user script folder `C:\Users\hanne\AppData\Roaming\Blender Foundation\Blender\3.2\scripts\addons`

blender uses the add-on folder name as the add-on name, to enable/disable/uninstall, do not confuse this with the operator class name

