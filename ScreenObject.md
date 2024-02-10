An object created on a [[Screen]]. You can edit the properties as if it was a normal table. Ex: Text.Size = UDim2.new(1, 0, 1, 0)

## Table of contents

### Methods
* [`void ScreenObject:ChangeProperties(dictionary properties)`](#void-screenobjectchangepropertiesdictionary-properties)
* [`void ScreenObject:AddChild(ScreenObject child)`](#void-screenobjectaddchildscreenobject-child)
* [`ScreenObject ScreenObject:Clone()](#screenobject-screenobject-clone)
* [`void ScreenObject:Destroy()`](#void-screenobjectdestroy)

___

## `void ScreenObject:ChangeProperties(dictionary properties)`

> Sets the given `properties` for the ScreenObject.

___

## `void ScreenObject:AddChild(ScreenObject child)`

> Parents the given ScreenObject to this one.

___


## `void ScreenObject ScreenObject:Clone()`

> Create a copy of the ScreenObject and all its children, ignoring ScreenObjects that are not [Archivable](https://create.roblox.com/docs/reference/engine/classes/Instance#Archivable).

___

## `void ScreenObject:Destroy()`

> Destroys this ScreenObject and all its children.