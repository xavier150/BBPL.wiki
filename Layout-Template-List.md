# Layout Template List

The template list provides a collection, an active item, and add, remove,
move and duplicate buttons.

## Setup

Import BBPL and define the item, drawer and list in your add-on module:

```py
import bpy
from . import bbpl

template_types = bbpl.blender_layout.layout_template_list.types
BBPL_UL_TemplateItemDraw = template_types.create_template_item_draw_class()

class MyAddon_UI_TemplateItem(bpy.types.PropertyGroup):
    use: bpy.props.BoolProperty(name="Use", default=True)
    name: bpy.props.StringProperty(name="Name", default="MyItem")
    folder: bpy.props.StringProperty(name="Category", default="")

class MYADDON_UL_TemplateItemDraw(BBPL_UL_TemplateItemDraw):
    pass

MyAddon_UI_TemplateList = template_types.create_template_list_class(
    MyAddon_UI_TemplateItem, MYADDON_UL_TemplateItemDraw
)
MyAddon_UI_TemplateList.template_collection_uilist_class_name = "MYADDON_UL_TemplateItemDraw"
```

The factory-created list class is registered directly rather than subclassed:
this also keeps its RNA properties available in Blender 2.80.

Register BBPL first, then your item, drawer, and list. Unregister them in
reverse order:

```py
def register():
    bbpl.register()
    bpy.utils.register_class(MyAddon_UI_TemplateItem)
    bpy.utils.register_class(MYADDON_UL_TemplateItemDraw)
    bpy.utils.register_class(MyAddon_UI_TemplateList)
    bpy.types.Scene.my_properties_list = bpy.props.PointerProperty(type=MyAddon_UI_TemplateList)

def unregister():
    del bpy.types.Scene.my_properties_list
    bpy.utils.unregister_class(MyAddon_UI_TemplateList)
    bpy.utils.unregister_class(MYADDON_UL_TemplateItemDraw)
    bpy.utils.unregister_class(MyAddon_UI_TemplateItem)
    bbpl.unregister()
```

Draw the list in a panel's `draw(self, context)` method:

```py
context.scene.my_properties_list.draw(self.layout)
```

![Layout Template List](images/layout_template_list.webp)

The default drawer displays the index and the item's `use` and `name`
properties. To customize it, replace the drawer class above with:

```py
class MYADDON_UL_TemplateItemDraw(BBPL_UL_TemplateItemDraw):
    def draw_item_content(self, context, layout, data, item, icon, active_data, active_property, index, flt_flag):
        layout.label(text=str(index))
        layout.prop(item, "use", text="")
        row = layout.row()
        row.enabled = item.use
        row.prop(item, "name", text="")
```

Override `draw_item_content()`, not `draw_item()`: the base `draw_item()`
handles category rows and passes the real item and index to your method.

To change the default height, define the properties on the factory-created
list class before registration:

```py
MyAddon_UI_TemplateList.__annotations__["rows"] = bpy.props.IntProperty(default=3, options=set())
MyAddon_UI_TemplateList.__annotations__["maxrows"] = bpy.props.IntProperty(default=3, options=set())
```

Selection, height, category expansion and display-row properties are UI state
and are not animatable. Existing F-Curves are not removed automatically. Item
properties can still be animated when their definitions allow it.

## List API

- `draw(layout)` draws the list and buttons.
- `get_template_collection()` returns the item collection.
- `get_active_index()` returns the active index; `get_active_item()` returns
  the active item or `None`.
- `add()`, `clear()`, `find(name)` and `items()` delegate to the collection.
- `len(my_list)`, `iter(my_list)` and `my_list[index]` are also available.

## Categories

Categories are a display overlay: `get_item_category()` returns a string for
each item. Items with the same string are grouped; an empty string puts an
item at the root.

![Layout Template List Categories](images/layout_template_list_categories.webp)

Before registering the list from the setup example, enable categories and
provide a function returning the item's category:

```py
def get_item_category(self, item):
    return item.folder

MyAddon_UI_TemplateList.use_categories = True
MyAddon_UI_TemplateList.get_item_category = get_item_category
```

For items `1 -> "ABC"`, `2 -> "ABC"`, `3 -> "ABC"`, `4 -> ""`,
`5 -> "DEF"`, the list looks like this after collapsing DEF:

```
▼ ABC
    1
    2
    3
4
▶ DEF
```

- Categories are ordered by first appearance; root items keep their position.
- Click a category header to expand or collapse it, or click an item to select it.
- Categories are expanded by default. Their states are saved in
  `category_states` with the .blend file.
- If the active item is in a collapsed category, its header is highlighted.
- The drawer receives the real item and its index in the original collection.

### Category API

- `is_category_expanded(category)` returns the expansion state.
- `set_category_expanded(category, expanded)` sets the state.
- `get_category_state(category)` returns the state or `None` if not set.
- `get_item_indexes_by_category()` returns a dictionary of category names and
  item indexes in first-appearance order.
- `sync_display_rows()` rebuilds the displayed rows; it does nothing when
  categories are disabled.

### Synchronization and limitations

In categories mode, the UIList displays `display_rows` rather than the
original collection. The list buttons synchronize it immediately. Other
changes are detected on the next draw and synchronized by a deferred timer
for lists owned by a Scene or Object, so the display can be one redraw late.
For other owners, call `sync_display_rows()` outside `draw()`. Call it after
scripted changes if the rows must be correct immediately.

`rows` and `maxrows` are ignored in categories mode. The alphabetical sort
option is ignored, but name filtering still applies to items.
