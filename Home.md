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

## max
1. install pip `"C:\Program Files\Autodesk\3ds Max 2024\Python\python.exe" -m ensurepip --upgrade`
2. install pip random pip package `"C:\Program Files\Autodesk\3ds Max 2024\Python\python.exe" -m pip install --user pillow`
3. they are installed too `c:\users\hanne\appdata\roaming\python\python39\site-packages`
4. paths loaded in max:
```
C:\Program Files\Autodesk\3ds Max 2024\python39.zip
C:\Program Files\Autodesk\3ds Max 2024\Python\DLLs
C:\Program Files\Autodesk\3ds Max 2024\Python\lib
C:\Program Files\Autodesk\3ds Max 2024
C:\Users\hanne\AppData\Roaming\Python\Python39\site-packages
C:\Program Files\Autodesk\3ds Max 2024\Python
C:\Program Files\Autodesk\3ds Max 2024\Python\lib\site-packages
```

- install plugins to 
  - `C:\Users\hanne\AppData\Roaming\Python\Python39\site-packages` ⚠️ BUT SHARED WITH NON MAX PYTHON !!!
- usermacros mcr to 
  - `C:\Users\hanne\AppData\Local\Autodesk\3dsMax\2024 - 64bit\ENU\usermacros`

`getDir #userMacros` -> `C:\Users\hanne\AppData\Local\Autodesk\3dsMax\2024 - 64bit\ENU\usermacros`

### packages / plugins are advanced, skip for now
- [packages?](https://help.autodesk.com/view/3DSMAX/2020/ENU/?guid=__developer_writing_plug_ins_packaging_plugins_packagexml_example_html)
- plugins - [package plugins](https://help.autodesk.com/view/MAXDEV/2022/ENU/?guid=Max_Developer_Help_writing_plug_ins_plugin_package_packaging_plugins_html) 
  - `C:\Users\hanne\AppData\Roaming\Autodesk\ApplicationPlugins\MyPlugin`
- good sample plugin. from macroscript! https://help.autodesk.com/view/MAXDEV/2022/ENU/?guid=Max_Developer_Help_writing_plug_ins_plugin_package_packagexml_example_html


open the [plugin manager](https://knowledge.autodesk.com/support/3ds-max/learn-explore/caas/CloudHelp/cloudhelp/2020/ENU/3DSMax-Customizing/files/GUID-68E2273A-6E4A-4995-B40E-18D6575E2823-htm.html) from the menu: `customize/plug-in manager`. The plug-in manager only shows C++ plugins, not scripted ones.

