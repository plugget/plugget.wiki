---
title: ToDo - 3Ds Max
---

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
	  - we can isntall here by default, but let user provide a path to install to instead. if they env manage their scripts.
	  - docs on [user settings folder](https://help.autodesk.com/view/3DSMAX/2023/ENU/?guid=GUID-EB50FC81-2E90-4CEA-884D-A8C6DE45BC0D), or [open](file:////C:\Users\hanne\AppData\Roaming\Python\Python39\site-packages) user settings folder
- usermacros mcr to 
  - `C:\Users\hanne\AppData\Local\Autodesk\3dsMax\2024 - 64bit\ENU\usermacros`
	  - see ADSK_3DSMAX_MACROS_ADDON_DIR for additional paths, more info [here](https://help.autodesk.com/view/3DSMAX/2023/ENU/?guid=GUID-EB50FC81-2E90-4CEA-884D-A8C6DE45BC0D), or [open in explorer](file:////C:\Users\hanne\AppData\Local\Autodesk\3dsMax\2024%20-%2064bit\ENU\usermacros)
- icons, ...

`getDir #userMacros` -> `C:\Users\hanne\AppData\Local\Autodesk\3dsMax\2024 - 64bit\ENU\usermacros`

# packages / plugins are advanced

we should package everything.
even just a single maxscript.
seems most compatible with what we want. but extra work 

this is the link [package plugins](https://help.autodesk.com/view/MAXDEV/2022/ENU/?guid=Max_Developer_Help_writing_plug_ins_plugin_package_packaging_plugins_html) 

#### extra info (not needed)
- [packages?](https://help.autodesk.com/view/3DSMAX/2020/ENU/?guid=__developer_writing_plug_ins_packaging_plugins_packagexml_example_html)
- plugins - 
  - `C:\Users\hanne\AppData\Roaming\Autodesk\ApplicationPlugins\MyPlugin`
- good sample plugin. from macroscript! https://help.autodesk.com/view/MAXDEV/2022/ENU/?guid=Max_Developer_Help_writing_plug_ins_plugin_package_packagexml_example_html

- lots of tips on packaging and [new pipeline stuff](https://help.autodesk.com/view/3DSMAX/2022/ENU/?guid=GUID-EB50FC81-2E90-4CEA-884D-A8C6DE45BC0D) from max 2022 https://cganimator.com/how-to-manage-tools-part-1-scripts-featuring-new-pipeline-integration/

open the [plugin manager](https://knowledge.autodesk.com/support/3ds-max/learn-explore/caas/CloudHelp/cloudhelp/2020/ENU/3DSMax-Customizing/files/GUID-68E2273A-6E4A-4995-B40E-18D6575E2823-htm.html) from the menu: `customize/plug-in manager`. The plug-in manager only shows C++ plugins, not scripted ones.

Python code to print installed maxscripts to console, [source](https://help.autodesk.com/view/MAXDEV/2022/ENU/?guid=GUID-3DC75DDE-E4BC-4033-ABA9-A42063036CB9) 
```python
import pymxs
pymxs.runtime.macros.list()
```

Maxscript:
```maxscript
myStringStream = stringStream ""
macros.list to:myStringStream
```

## macroscript
- maxscript [info on macros ](https://help.autodesk.com/view/MAXDEV/2022/ENU/?guid=GUID-3DC75DDE-E4BC-4033-ABA9-A42063036CB9)

⚠️ if macro file doesn't end in `.mcr`, then copying it to the appdata folder won't auto install the macro on startup
We can manually execute the script. Use double slashes for the path 
`FileIn "C:\\Users\\hanne\\AppData\\Local\\Autodesk\\3dsMax\2024 - 64bit\\ENU\\usermacros\\test\\FlatironMultiBake.mcr"`
This creates a new macroscript in the user's macroscript folder.

⚠️ using macros.load doesnt refresh max macros currently, but this does
```maxscript
a = getDir #userMacros
macros.load(a)
```
```python
import pymxs
folder_path = pymxs.runtime.getDir("#userMacros")
pymxs.runtime.macros.load(folder_path)
```

- execute macro works after restarting. e.g. `macros.run "3d-io" "FlatironMultiBake"`