## Starting off
The very first thing you should do is create a [DFrame](https://wiki.facepunch.com/gmod/DFrame) as this will be your canvas, so to speak, for placing Derma on.

### Code
```xaml
<DFrame x:Class="Frame" SetPos="5,5" SetSize="300,150" SetTitle="Name window" SetVisible="True" SetDraggable="False" ShowCloseButton="True" MakePopup="">
</DFrame>
```

### Output
<img width="320" height="170" alt="изображение" src="https://github.com/user-attachments/assets/23857cf9-26d5-4c9b-8f5c-4d62118f7aa0" />

## Painting Derma

### What is it?
As useful as Derma is for the Lua coder, its ugly as sin and sometimes you want a really nice looking menu. You can solve this by overriding the panel's Paint function which you can do on every single Derma element. Overriding the function means that the panel will be invisible until you draw something on it; if you would like to draw on the current panel you might try the [PANEL:PaintOver](https://wiki.facepunch.com/gmod/PANEL:PaintOver) function.
```xaml
<Lua>
-- We are defining custom paint functions here to call them at elements
local FramePaint = function( self, w, h ) -- 'function Frame:Paint( w, h )' won't work
	draw.RoundedBox( 0, 0, 0, w, h, Color( 231, 76, 60, 150 ) ) -- Draw a red box instead of the frame
end
local ButtonPaint = function( self, w, h )
	draw.RoundedBox( 0, 0, 0, w, h, Color( 41, 128, 185, 250 ) ) -- Draw a blue button
end
</Lua>

<DFrame x:Class="Frame" SetPos="5,5" SetSize="300,300" SetTitle="Test panel" SetVisible="True" SetDraggable="False" ShowCloseButton="True" Center="" MakePopup="" Paint="FramePaint(sender,width,height)">
    <!-- Also you can use inline code as here in DoClick -->
    <DButton x:Class="Button" SetText="Click me I am pretty!" SetTextColor="#FFFFFF" SetPos="100,100" SetSize="100,30" DoClick="print('I was clicked!')" Paint="ButtonPaint(sender,width,height)"/>
</DFrame>
```

### Output
<img width="328" height="319" alt="изображение" src="https://github.com/user-attachments/assets/8db5812c-5647-4586-b07a-fcd4e35e9cfa" />

## User Inputs

Your Derma menus might not be of much use if you don't know how to grab data from them; whether it would be user-typed text, a button click, or a checkbox.

Let's create a [DTextEntry](https://wiki.facepunch.com/gmod/DTextEntry) so the player can input their name and when they press enter! We can then assign the entered value to a variable to reference later or even use the [net](https://wiki.facepunch.com/gmod/net) and send their name to the server for saving.

### Example Code
```xaml
<Lua>
local FramePaint = function( self, w, h )
	draw.RoundedBox( 0, 0, 0, w, h, Color( 231, 76, 60, 150 ) )
end
local ButtonPaint = function( self, w, h )
	draw.RoundedBox( 0, 0, 0, w, h, Color( 41, 128, 185, 250 ) )
end
</Lua>

<DFrame x:Class="Frame" SetPos="5,5" SetSize="300,300" SetTitle="Test panel" SetVisible="True" SetDraggable="False" ShowCloseButton="True" Center="" MakePopup="" Paint="FramePaint(sender,width,height)">
    <DTextEntry x:Class="NameEntry" SetText="Your Name" SetPos="25,50" SetSize="75,85"/>
	<Lua>
	-- This is the only way to handle custom functions. Inline code is only for DoClick and Paint
	NameEntry.OnEnter = function(s)
		print(s:GetText())
	end
	</Lua>
</DFrame>
```

Now say we wanted the player to pick a color, which could be used for coloring their player or their name in chat, and then they would confirm it by pressing a button.

### Example Code
```xaml
<Lua>
local FramePaint = function( self, w, h )
	draw.RoundedBox( 0, 0, 0, w, h, Color( 231, 76, 60, 150 ) )
end
local ButtonPaint = function( self, w, h )
	draw.RoundedBox( 0, 0, 0, w, h, Color( 41, 128, 185, 250 ) )
end
</Lua>

<DFrame x:Class="Frame" SetPos="5,5" SetSize="300,300" SetTitle="Test panel" SetVisible="True" SetDraggable="False" ShowCloseButton="True" Center="" MakePopup="" Paint="FramePaint(sender,width,height)">
    <DColorMixer x:Class="ColorPicker" SetPos="50,50" SetSize="200,200" SetPalette="True" SetAlphaBar="True" SetWangs="True" SetColor="#FFFFFF" />
    <DButton x:Class="ConfirmColor" SetText="I want this color" SetSize="90,30" SetPos="100,260"/>
	<!-- Attach a callback refering by x:Class is recommended way to handle user input from Button, TextEntry, etc. -->
	<Lua>
    ConfirmColor.DoClick = function()
		ChosenColor = ColorPicker:GetColor()
				
		PrintTable(ChosenColor) 
		--[[ Prints:
		r = 255 
		g = 255 
		b = 255
		a = 255
		]]
    end
    </Lua>
</DFrame>
```

### Output
<img width="320" height="314" alt="изображение" src="https://github.com/user-attachments/assets/9fad16d5-b3ce-4e29-9299-b643a79d1644" />