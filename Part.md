The base type for all objects.

## Table of contents

### Properties
* [`string Part.ClassName`](#string-partclassname)
* [`string Part.GUID`](#string-partguid)
* [`Vector3 Part.Position`](#vector3-partposition)
* [`CFrame Part.CFrame`](#cframe-partcframe)

### Methods
* [`Color3 Part:GetColor()`](#color3-partgetcolor-in-unstable)
* [`Vector3 Part:GetSize()`](#vector3-partgetsize-in-unstable)
* [`void Part:Trigger()`](#void-parttrigger)
* [`void Part:Configure(dictionary properties)`](#void-partconfiguredictionary-properties)
* [`EventConnection Part:Connect(string Event, function callback)`](#eventconnection-partconnectstring-eventname-function-callback)

### Events
* [`Part.Triggered`](#event-triggered)
* [`Part.Configured`](#event-configured)

___
# Properties

## `string Part.ClassName`

> A string representing the type of the object.
Ex: `Port`, `Screen`.

___

## `string Part.GUID`

> A [Globally Unique Identifier](https://en.wikipedia.org/wiki/Universally_unique_identifier) that represents this part. Mostly for internal use. However, a part's GUID can be used with [[GetPartFromPort|Microcontroller Globals#part-getpartfromportint--part-port-string-parttype]] to make a reference to its attached parts.

___

## `Vector3 Part.Position`

> The part's [Position](https://create.roblox.com/docs/reference/engine/classes/BasePart#Position).

___

## `CFrame Part.CFrame`

> The part's [CFrame](https://create.roblox.com/docs/reference/engine/classes/BasePart#CFrame).

___

# Methods

## `Color3 Part:GetColor()` <sup>[IN UNSTABLE]</sup>

> Gets the color of the part as a Color3.

___

## `Vector3 Part:GetSize()` <sup>[IN UNSTABLE]</sup>

> Gets the size of the part as a Vector3.

___

## `void Part:Trigger()`

> Activates the internal `:Triggered` event of the part. Not all parts tie their trigger signal functionality to this event, so this method should be avoided when possible. [TriggerPort](https://github.com/iimurpyh/pilot-lua/wiki/Microcontroller-Globals#void-triggerportint-port) can be used to produce actual trigger signals, and you can sometimes avoid signals altogether with other methods like by configuring the SwitchValue of a toggleable part.
___

## `void Part:Configure(Dictionary properties)`

> Updates the part's configuration options.
___

## `EventConnection Part:Connect(string Event, function callback)`

> Connects to an event on a part. Some parts have special events.
___
# Events

## `Event "Triggered"`

> An event which fires when the part is triggered.
___

## `Event "Configured"`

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