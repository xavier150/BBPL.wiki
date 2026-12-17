1. Import BBPL's action updater module.
```py
import bpy
from . import bbpl
from .bbpl.backward_compatibility import rig_action_updater
```

2. Create an instance of `RigActionUpdater`.
```py
my_rig_updater = rig_action_updater.RigActionUpdater()
```
`rig_action_updater.RigActionUpdater.update_action_curve_data_path()`
Update the data paths of FCurves in a given action by replacing old data paths with a new one.

`rig_action_updater.RigActionUpdater.remove_action_curve_by_data_path()`
Remove FCurves from a given action based on specified data paths.  

`rig_action_updater.RigActionUpdater.edit_action_curve()`
Edit FCurves in a given action based on specified data paths using a custom callback function.  

`rig_action_updater.RigActionUpdater.print_update_log()`
Print a log of the number of FCurves updated and removed.

3. Example of updating actions. This modifies all actions in the file; back up
your file and restrict the actions and paths to your own rig before running it.
```py
def Invert_old_rig_neck_callback(action, fcurve, data_path):
    if fcurve.array_index == 0: #X
        for keyframe_point in fcurve.keyframe_points:
            keyframe_point.co.y *= -1
            keyframe_point.handle_left.y *= -1
            keyframe_point.handle_right.y *= -1
            #keyframe_point.co.x = 10
    

def update_rig_backward_compatibility():

    print("Start update_rig_backward_compatibility")

    my_rig_updater = rig_action_updater.RigActionUpdater()
    for action in bpy.data.actions:

        ## Follow controllers rename
        my_rig_updater.update_action_curve_data_path(action, ['"]["Follow_c_Head"]'], '"]["Follow_Head"]', True)
        my_rig_updater.update_action_curve_data_path(action, ['"]["Follow_c_Skull_02"]'], '"]["Follow_Skull_02"]', True)
        my_rig_updater.update_action_curve_data_path(action, ['"]["Follow_c_Tongue_01"]'], '"]["Follow_Tongue_01"]', True)

        ## Game data controllers rename
        my_rig_updater.update_action_curve_data_path(action, ['pose.bones["c_BodyForward"]', 'pose.bones["BodyForward"]'], 'pose.bones["c_BaseBodyAim"]', True)
        my_rig_updater.update_action_curve_data_path(action, ['pose.bones["FootPrint_L"]'], 'pose.bones["c_FootPrint_L"]', True)

        ## Old deprecated controllers
        my_rig_updater.remove_action_curve_by_data_path(action, ['pose.bones["c_Hat"]', 'pose.bones["Hat"]'])
        my_rig_updater.remove_action_curve_by_data_path(action, ['pose.bones["c_Glasses"]', 'pose.bones["Glasses"]'])

        ## Hidden Rig Points that should not be animate
        my_rig_updater.remove_action_curve_by_data_path(action, ['pose.bones["rp_c_Eye', 'pose.bones["rp_Eye'])
        my_rig_updater.remove_action_curve_by_data_path(action, ['pose.bones["rp_Interp_'])

        my_rig_updater.edit_action_curve(action, ['pose.bones["c_Neck"].rotation_euler'], Invert_old_rig_neck_callback)
    
    print("End update_rig_backward_compatibility")
    my_rig_updater.print_update_log()

update_rig_backward_compatibility()
```
![image](images/rig_backward_compatibility.webp)