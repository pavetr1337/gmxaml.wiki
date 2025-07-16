## What are tags?
XAML is using tags to create components and parent them. To open a tag you need to place text inside angle brackets (for example, ``<Lua>``). To close tag you need to add a slash: ``</Lua>``.
If you don't want to place child tags inside parent, you can make a self-closed tag: ``<DButton/>``

## Inheritance
To make a child of tag, you can create it inside parent.
For example, this code:
```xaml
<DFrame x:Class="parent">
<DButton x:Class="child"/>
</DFrame>
```
Will return:
```lua
local parent = vgui.Create("DFrame")
local child = vgui.Create("DButton", parent)
```
So, button will be inside frame.

## What tags are supported?
- ``<Lua>`` - A tag for custom lua code insertion. It won't be inherited and can be on any place.
- ``<Any vgui element>`` - You can use a name of any vgui element to create it. Also it supports custom vgui elements.