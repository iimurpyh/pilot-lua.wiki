The base type for all objects.

## Table of contents

### Properties
* [`string Part.ClassName`](#string-partclassname)

### Methods
* [`Color3 Part:GetColor()`](#color3-partgetcolor-in-unstable)
* [`Vector3 Part:GetSize()`](#vector3-partgetsize-in-unstable)
* [`void Part:Trigger()`](#void-parttrigger)
* [`void Part:Configure(dictionary properties)`](#void-partconfiguredictionary-properties)
* [`void Part:Connect(string Event, function callback)`](#void-partconnectstring-eventname-function-callback)

### Events
* [`Event "Triggered"`](#event-triggered)
* [`Event "Configured"`](#event-configured)

___

## `string Part.ClassName`

> A string representing the type of the object.
Ex: `Port`, `Screen`.

___

## `Color3 Part:GetColor()` <sup>[IN UNSTABLE]</sup>

> Gets the color of the part as a Color3.

___

## `Vector3 Part:GetSize()` <sup>[IN UNSTABLE]</sup>

> Gets the size of the part as a Vector3.

___

## `void Part:Trigger()`

> Triggers functionality of the part.
Ex: Hyperdrive => Warp, Switch => Toggle on/off.
___

## `void Part:Configure(Dictionary properties)`

> Updates the part's configuration options.

## `void? Part:Connect(string Event, function callback)`

> Connects to an event on a part. Some parts have special events.

## `Event "Triggered"`

> An event which fires when the part is triggered.

## `Event "Configured"`

> An event which fires when the part is configured.

___

### Code examples

- Sets a switch's SwitchValue to be on.
```lua
local switch = GetPartFromPort(1, "Switch") -- Get the switch that is connected to the port with ID 1.
switch:Configure({ SwitchValue = true }) -- Enable the switch.
```

- Change the telescope coords with a keyboard and print out the data. Doesn't require formatting. Can be upgraded to use a screen instead of printing to the console.
```lua
local keyboard = GetPartFromPort(1, "Keyboard") -- Same deal here, but with a keyboard.
local telescope = GetPartFromPort(1, "Telescope")

keyboard:Connect("TextInputted", function(text) -- Attach the function to the event "TextInputted".
  telescope:Configure:({ ViewCoordinates = text .. ", false" })
  print(telescope:GetCoordinate())
end)
```