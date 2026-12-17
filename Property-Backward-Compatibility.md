`DataVariableUpdater` migrates values stored in `.blend` files when an addon renames or removes a registered property, or changes the items of an enum. It works on any data block that owns registered properties (objects, scenes, collections, bones, property groups...).

1. Import BBPL's data variable updater module.
```py
import bpy
from . import bbpl
from .bbpl.backward_compatibility import data_variable_updater
```

2. Create an instance of `DataVariableUpdater`.
```py
my_updater = data_variable_updater.DataVariableUpdater()
```

## Methods

`data_variable_updater.DataVariableUpdater.update_data_variable(data, old_var_names, new_var_name, callback=None)`
Move the stored value of any of `old_var_names` into the registered property `new_var_name`, then delete the old property. If `new_var_name` is already set, the old properties are removed and the existing value is kept. Without a callback the stored value is assigned as is. Pass a callback to convert it first (see below). `new_var_name` must not appear in `old_var_names`; use `update_enum_value()` to change the values of an existing enum.

`data_variable_updater.DataVariableUpdater.update_enum_value(data, name, value_mapping)`
Replace stored values in an existing single-value enum property (same name, new items). `value_mapping` keys are the stored values (integers or identifiers) and values are the destination identifiers. Unset and unmapped values are left unchanged. To keep the call idempotent, destination identifiers and their stored integers must not themselves be keys of the mapping.

`data_variable_updater.DataVariableUpdater.remove_data_variable(data, old_var_names)`
Delete the stored properties `old_var_names` without migrating their values.

`data_variable_updater.DataVariableUpdater.print_update_log()`
Print a log of the number of properties updated and removed.

## Callbacks

Callbacks receive `(data, old_var_name, new_var_name)` and return the value to assign to the new property.

`data_variable_updater.enum_callback(data, old_var_name, new_var_name, value_mapping=None)`
Convert a stored enum value (integer index or identifier) into an identifier of the new enum property. Pass `value_mapping` with `functools.partial` when items were renamed between the old and the new property. Unknown values raise `ValueError`, so the old property is kept and an error is printed instead of silently falling back to another item. Enums with dynamic items (`items=` callback) cannot be inspected through RNA, so the stored value must already be an identifier; Blender validates it on assignment.

`data_variable_updater.object_pointer_callback(data, old_var_name, new_var_name)`
Keep the stored `bpy.types.Object` reference for a `PointerProperty`, or `None` when the stored value is not an object.

Helper functions are available to write your own callbacks:
- `data_variable_updater.property_sources(data)` returns the containers that may hold stored values.
- `data_variable_updater.legacy_value(data, name)` returns the first stored value for `name`, or raises `KeyError`.

## Blender 5 note

Since Blender 5.0, registered properties can be stored in "system properties" (`bl_system_properties_get()`) separately from custom ID properties (`data["name"]`). All methods and callbacks check both storages, so the same migration code works for files saved with Blender 4.x and 5.x.

## Example

```py
from functools import partial

import bpy
from . import bbpl
from .bbpl.backward_compatibility.data_variable_updater import enum_callback
from .bbpl.backward_compatibility.data_variable_updater import object_pointer_callback

# Old stored value (integer index or identifier) -> new identifier.
EXPORT_PROCEDURE_MAPPING = {
    1: "standard_fbx",
    "custom_fbx_export": "standard_fbx",
}

def update_property_backward_compatibility():

    print("Start update_property_backward_compatibility")

    my_updater = bbpl.backward_compatibility.data_variable_updater.DataVariableUpdater()
    export_procedure_callback = partial(enum_callback, value_mapping=EXPORT_PROCEDURE_MAPPING)

    for obj in bpy.data.objects:

        ## Enum items renamed, property name unchanged
        my_updater.update_enum_value(obj, "my_export_procedure", EXPORT_PROCEDURE_MAPPING)

        ## Simple rename
        my_updater.update_data_variable(obj, ["exportFolderName"], "my_export_folder_name")

        ## Several old names for the same property
        my_updater.update_data_variable(obj, ["StaticMeshLightMapEnum", "my_light_map_enum"], "my_light_map_mode", enum_callback)

        ## Enum renamed with the same items
        my_updater.update_data_variable(obj, ["ExportEnum"], "my_export_type", enum_callback)

        ## Enum renamed with renamed items
        my_updater.update_data_variable(obj, ["old_export_procedure"], "my_export_procedure", export_procedure_callback)

        ## Pointer to an object
        my_updater.update_data_variable(obj, ["Ue4Lod1"], "my_lod_target1", object_pointer_callback)

        ## Deprecated property
        my_updater.remove_data_variable(obj, ["exportAxisForward", "exportAxisUp"])

    print("End update_property_backward_compatibility")
    my_updater.print_update_log()

update_property_backward_compatibility()
```

Run the migration from a `bpy.app.handlers.load_post` handler so files are updated when they are opened.
