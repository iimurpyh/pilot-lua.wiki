The base type for all objects.

## Table of contents

### Properties
* [`string Part.ClassName`](#string-partclassname)
* [`string Part.GUID`](#string-partclassname)

### Methods
* [`Color3 Part:GetColor()`](#color3-partgetcolor-in-unstable)
* [`Vector3 Part:GetSize()`](#vector3-partgetsize-in-unstable)
* [`void Part:Trigger()`](#void-parttrigger)
* [`void Part:Configure(dictionary properties)`](#void-partconfiguredictionary-properties)
* [`EventConnection Part:Connect(string Event, function callback)`](#eventconnection-partconnectstring-eventname-function-callback)

### Events
* [`Part.Triggered`](#eventtriggered)
* [`Part.Configured`](#partconfigured)

___
# Properties

## `string Part.ClassName`

> A string representing the type of the object.
Ex: `Port`, `Screen`.

___

## `string Part.GUID`

> A [Globally Unique Identifier](https://en.wikipedia.org/wiki/Universally_unique_identifier) that represents this part. Almost exclusively for internal use, although getting the GUID of a part can sometimes be useful with specific applications of GetPartFromPort.

___
# Methods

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
___

## `EventConnection Part:Connect(string Event, function callback)`

> Connects to an event on a part. Some parts have special events.
___
# Events

## `Event Part.Triggered`

> An event which fires when the part is triggered.
___

## `Event Part.Configured`

> An event which fires when the part is configured.

___

### Code examples
```lua
local switch = GetPartFromPort(1, "Switch") --> Get the switch that is connected to the port with ID 1.
switch:Configure({ SwitchValue = true }) --> Enable the switch.
```

```lua
local port1 = GetPort(1) --> Get the Port part with ID 1
local port2 = GetPort(2)

--> When port 1 gets triggered, it triggers port 2.
port1:Connect("Triggered", function()
  port2:Trigger()
end)
```