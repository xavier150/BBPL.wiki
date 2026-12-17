![image](images/layout_accordion.webp)

A simple Accordion you can expand or collapse with UI inside.
Work on older versions of Blender with all UI types.

## How use

1. Import BBPL, register it before creating the pointer, and remove the pointer
before unregistering BBPL:
``` py
import bpy
from . import bbpl

def register():
    bbpl.register()
    bpy.types.Scene.my_accordion_pointer = (
        bbpl.blender_layout.layout_accordion.add_ui_accordion(name="My Accordion")
    )

def unregister():
    del bpy.types.Scene.my_accordion_pointer
    bbpl.unregister()
```

2. In a panel's `draw()` method, use `is_expanded()` to check its state:
``` py
def draw(self, context):
    accordion = bbpl.blender_layout.layout_accordion.get_accordion(
        context.scene, "my_accordion_pointer"
    )
    if accordion is not None:
        header, panel = accordion.draw(self.layout)
        if accordion.is_expanded() and panel is not None:
            panel.label(text="Data to show when expanded")
```

Alternatively, check whether the returned panel is available:
``` py
def draw(self, context):
    accordion = bbpl.blender_layout.layout_accordion.get_accordion(
        context.scene, "my_accordion_pointer"
    )
    if accordion is not None:
        header, panel = accordion.draw(self.layout)
        if panel is not None:
            panel.label(text="Data to show when expanded")
```

The accordion's `expend` property is UI state and is not animatable.
Existing F-Curves are not removed automatically.

## Result

Here the result in my addon [Blender For Unreal Engine](https://github.com/xavier150/Blender-For-UnrealEngine-Addons):
  
![Layout Extent Sections](images/layout_accordion_example.webp)

That work too in nodes UI.  
![image](images/layout_accordion_nodes.webp)

### Detail

The accordion uses `panel_prop()` in UI regions on Blender 4.1 and newer.
Other regions and earlier versions use the fallback layout.

Before 4.1  
![image](images/layout_accordion_before_4_1.webp)

Now in version 4.1 and newer versions  
![image](images/layout_accordion_4_1_plus.webp)

