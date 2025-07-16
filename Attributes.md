## What are attributes?
You can use attributes to define custom properties for vgui elements. To define an attribute you need to write ``FunctionName="value"`` inside tag. Value should be in quotes, data type will be parsed automatically.

## What data types are supported?
- Numbers - integer and decimals
- Strings
- Vectors and Angles
- Colors (input in HEX - output in Color)
- Screen scales (``vw``, ``vh``)
- Boolean (``true``, ``false`` in any registers)
- Some enums (``DOCK`` enum in any registers)
- Data, separated by comma (``SetPos="1,2"``, for example)

> [!CAUTION]
> Panel variables, tables and most functions **aren't supported**. Call them in lua block instead.
Also, I'm working on adding "raw" strings to ignore type checks for some values.

## What atrributes are supported?
- x:Class - that's only one required attribute. It's used to define a component name and refer to it.

Example:
```xaml
<DButton x:Class="CoolButton"/>
```
Returns
```lua
local CoolButton = vgui.Create("DButton")
```

- DoClick - You should call it like ``DoClick="<functionName>(sender)"``
- Paint - You should call it like ``Paint="<functionName>(sender,width,height)"``
- Most of Derma functions - well, I cannot guarantee that all attributes are working well, if you found one that doesn't work - write in issues.