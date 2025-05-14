![image](https://github.com/xavier150/BleuRavenBlenderPythonLibrary/assets/7216958/5be147d6-2081-4874-98a4-0aeceb65dc1e)

A simple Accordion you can expand or collapse with UI inside.
Work on older versions of Blender with all UI types.

## How use

1. Import and register bbpl.
``` py
from . import bbpl
def register():
    bbpl.register()

def unregister():
    bbpl.unregister()
```

2. Create and register and accordion pointer using add_ui_accordion() from bbpl.blender_layout.layout_accordion.
``` py
def register():
    bpy.types.Scene.my_accordion_pointer = bbpl.blender_layout.layout_accordion.add_ui_accordion(name="My Accordion ")
```

3. Add your accordion pointer in a draw function.
And use is_expend() to check if the accordion is open or not.  
You can also check if panel property is valid to know if the accordion is open or not.
``` py
accordion = bbpl.blender_layout.layout_accordion.get_accordion(scene, "my_accordion_pointer")
header, panel = accordion.draw(layout)
if scene.my_accordion_pointer.is_expend():
    panel.label(text=Data to showed here when is expend.)
```

Or you can also check if panel property is valid to know if the accordion is open or not.
``` py
accordion = bbpl.blender_layout.layout_accordion.get_accordion(scene, "my_accordion_pointer")
header, panel = accordion.draw(layout)
if panel:
    panel.label(text=Data to showed here when is expend.)
```

## Result

Here the result in my addon [Blender For Unreal Engine](https://github.com/xavier150/Blender-For-UnrealEngine-Addons):
  
![Layout Extent Sections](https://github.com/xavier150/BleuRavenBlenderPythonLibrary/assets/7216958/7fceb7a9-2c33-47dc-b9d0-6e53229aebf6)

That work too in nodes UI.  
![image](https://github.com/user-attachments/assets/52aea26a-bcd5-4a16-a339-e98e6344dc0c)

### Detail

In internal accordion now use `panel_prop()` in Blender 4.1 and new versions.  
`panel_prop()` was added only in Blender 4.1.

Before 4.1  
![image](https://github.com/user-attachments/assets/79cd7b5a-370b-47bf-950b-1afd9a1c13d8)

Now in version 4.1 and newer versions  
![image](https://github.com/user-attachments/assets/8dffe15d-759e-4589-8888-a3ef7e54e18c)

