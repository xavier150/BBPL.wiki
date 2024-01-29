For use this:  
![image](https://github.com/xavier150/BleuRavenBlenderPythonLibrary/assets/7216958/5be147d6-2081-4874-98a4-0aeceb65dc1e)

1. Import and register bbpl.
```
from . import bbpl
def register():
    bbpl.register()

def unregister():
    bbpl.unregister()
```

2. Create and register and accordion pointer using add_ui_accordion() from bbpl.blender_layout.layout_accordion.
```
def register():
    bpy.types.Scene.my_accordion_pointer = bbpl.blender_layout.layout_accordion.add_ui_accordion(name="My Accordion ")
```

3. Add your accordion pointer in a draw function.
And use is_expend() to check if the accordion is open or not.
```
scene.my_accordion_pointer .draw(layout)
if scene.my_accordion_pointer .is_expend():
    pass # Data to show when is expend...
```
Here the result in my addon [Blender For Unreal Engine](https://github.com/xavier150/Blender-For-UnrealEngine-Addons):
  
![Layout Extent Sections](https://github.com/xavier150/BleuRavenBlenderPythonLibrary/assets/7216958/7fceb7a9-2c33-47dc-b9d0-6e53229aebf6)