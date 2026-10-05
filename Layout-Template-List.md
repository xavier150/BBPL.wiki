1. Import and register bbpl.
```py
from . import bbpl
def register():
    bbpl.register()

def unregister():
    bbpl.unregister()
```

2. Create a child class of BBPL_UI_TemplateItem, BBPL_UL_TemplateItemDraw and BBPL_UI_TemplateList from bbpl.blender_layout.layout_template_list.  
        - BBPL_UI_TemplateList manage the list and actions.  
        - BBPL_UI_TemplateItem manage the item and content.  
        - BBPL_UL_TemplateItemDraw manage how the item should draw.
In your TemplateList class you need set your Item Class and Draw Item Class.
```py
BBPL_UI_TemplateItem = bbpl.blender_layout.layout_template_list.types.create_template_item_class()
BBPL_UL_TemplateItemDraw = bbpl.blender_layout.layout_template_list.types.create_template_item_draw_class()
BBPL_UI_TemplateList = bbpl.blender_layout.layout_template_list.types.create_template_list_class(BBPL_UI_TemplateItem, BBPL_UL_TemplateItemDraw)


class MyAddon_UI_TemplateItem(BBPL_UI_TemplateItem): # Item class (bpy.types.PropertyGroup)
    pass

class MyAddon_UI_TemplateItemDraw(BBPL_UL_TemplateItemDraw): # Draw Item class (bpy.types.UIList)
    pass

class MyAddon_UI_TemplateList(BBPL_UI_TemplateList): # Template List class
    template_collection: bpy.props.CollectionProperty(type=MyAddon_UI_TemplateItem)
    template_collection_uilist_class_name = "MyAddon_UI_TemplateItemDraw"
```

3. register the childs class and create a pointer of your TemplateList class.
```py
bpy.utils.register_class(MyAddon_UI_TemplateItem)
bpy.utils.register_class(MyAddon_UI_TemplateItemDraw)
bpy.utils.register_class(MyAddon_UI_TemplateList) # Need be register after Item and Draw Item.

bpy.types.Scene.my_properties_list = bpy.props.PointerProperty(type=MyAddon_UI_TemplateList)
```

You can now use draw(layout: bpy.types.UILayout) on your list for draw in the UI  
```py
my_properties_list.draw(layout)
```

Here the result:  
![Layout Template List](https://github.com/xavier150/BleuRavenBlenderPythonLibrary/assets/7216958/fd498044-eb73-4da7-a413-1aa096f4ba77)

4. Edit your Item Class like an bpy.types.PropertyGroup for add the content and property you need.
```py
# Example
class MyAddon_UI_TemplateItem(BBPL_UI_TemplateItem): # Your Item class
    use: bpy.props.BoolProperty(
        name="Use",
        default=True
        )

    name: bpy.props.StringProperty(
        name="Bone groups name",
        description="Your bone group",
        default="MyGroup",
        )
```

5. Edit your Draw Item Class by overriding `draw_item_content()`. It has the same parameters as `draw_item()` from the bpy.types.UIList API ([Basic UIList Example](https://docs.blender.org/api/current/bpy.types.UIList.html)), plus `flt_flag`.  
Do not override `draw_item()` itself: the base class uses it to handle the categories (see below) before calling `draw_item_content()` with the real item.
```py
# Example
class MyAddon_UI_TemplateItemDraw(BBPL_UL_TemplateItemDraw): # Your Draw Item class
    def draw_item_content(self, context, layout, data, item, icon, active_data, active_propname, index, flt_flag):

        prop_line = layout

        indexText = layout.row()
        indexText.alignment = 'LEFT'
        indexText.scale_x = 1
        indexText.label(text=str(index))

        prop_use = prop_line.row()
        prop_use.alignment = 'LEFT'
        prop_use.prop(item, "use", text="")

        #icon = bbpl.ui_utils.getIconByGroupTheme(item.theme)
        icon = "NONE"

        prop_data = prop_line.row()
        prop_data.alignment = 'EXPAND'
        prop_data.prop(item, "name", text="")
        prop_data.enabled = item.use
```

6. (Optional) Set the list height with `rows` and `maxrows` (default 6) on your Template List class.
```py
class MyAddon_UI_TemplateList(BBPL_UI_TemplateList):
    template_collection: bpy.props.CollectionProperty(type=MyAddon_UI_TemplateItem)
    template_collection_uilist_class_name = "MyAddon_UI_TemplateItemDraw"
    rows: bpy.props.IntProperty(default=3)
    maxrows: bpy.props.IntProperty(default=3)
```

7. API
   - draw(layout: bpy.types.UILayout) for draw the template.
   - get_template_collection() for get the list collection. Now you can also use len()
   - get_active_index() Get the active index
   - get_active_item() Get the active item
   - add() Add a new item and return it
   - clear() Remove all the items
   - find(name) Return the index of the item with this name, -1 if not found
   - items() Same as the CollectionProperty items()

  BBPL_UI_TemplateList can be used with the native list fonctions like len(), iter(), my_list[index]...

## Categories

The items can be grouped under collapsible headers, like folders. The categories are dynamic: there is no "folder" item in your collection, a category is just a string returned for each item. Items with the same string are grouped together, items with an empty string stay at the root.

![Layout Template List Categories](images/layout_template_list_categories.png)

1. Enable the categories on your Template List class with `use_categories = True` and override `get_item_category()` to return the category of an item.
```py
class MyAddon_UI_TemplateItem(BBPL_UI_TemplateItem):
    name: bpy.props.StringProperty(default="MyItem")
    folder: bpy.props.StringProperty(default="")

class MyAddon_UI_TemplateList(BBPL_UI_TemplateList):
    template_collection: bpy.props.CollectionProperty(type=MyAddon_UI_TemplateItem)
    template_collection_uilist_class_name = "MyAddon_UI_TemplateItemDraw"
    use_categories = True

    def get_item_category(self, item: MyAddon_UI_TemplateItem) -> str:
        return item.folder  # "" = no category (root)
```

That's all. With the items `1 -> "ABC"`, `2 -> "ABC"`, `3 -> "ABC"`, `4 -> ""`, `5 -> "DEF"` the list is drawn like this:
```
▼ ABC
    1
    2
    3
4
▶ DEF
```

2. Behavior
   - Categories are ordered by first appearance: the header of a category is placed where its first item is in the collection. Root items keep their position.
   - Click on a header row to collapse / expand the category. Click on an item row to make it active, like a regular list.
   - A category is expanded by default. The states are stored in the list (`category_states`, a CollectionProperty with `name` and `expanded`), so they are saved with the .blend file.
   - When the active item is inside a collapsed category, its header row is highlighted instead.
   - Your `draw_item_content()` is called with the real item and its real index in the collection. Nothing changes for your items or your export code, the categories are only a display overlay.

3. API
   - is_category_expanded(category: str) -> bool
   - set_category_expanded(category: str, expanded: bool)
   - get_category_state(category: str) Return the state PropertyGroup of this category, None if it was never collapsed/expanded by the user.
   - get_item_indexes_by_category() Return a dict `{category: [item indexes]}` ordered by first appearance.
   - sync_display_rows() Rebuild the displayed rows from the collection.

4. Synchronisation  
In categories mode the UIList does not draw `template_collection` directly but `display_rows`, a collection of rows (category header or reference to an item index) that BBPL keeps in sync with your items. The sync is automatic:
   - the add / remove / move / duplicate buttons sync right away,
   - any other change (an item changing of category, items added by script...) is detected on the next draw and synced in a deferred timer, since Blender does not allow writing properties during a draw. This means the list can be one redraw late after such a change.

   If you modify the collection by script and need the list to be correct right away (for example before reading `active_display_row`), call `my_properties_list.sync_display_rows()` after your change. It is a no-op when `use_categories` is False.

5. Limitations
   - `rows` and `maxrows` are ignored in categories mode: all the visible rows are drawn, there is no scrolling.
   - The alphabetical sort option of the UIList is ignored (the name filter still works on the real items).
   - If your Draw Item Class overrides `draw_item()` instead of `draw_item_content()`, the categories are not drawn.
