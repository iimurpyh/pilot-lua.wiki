A part which displays information about solar systems and planet bodies within those systems.

## Table of contents
* [`iterator StarMap:GetBodies()`](#iterator-starmapgetbodies)
* [`iterator StarMap:GetSystems()`](#iterator-starmapgetsystems)

___

## `iterator StarMap:GetBodies()`

> Returns an iterator which goes over the coordinates of every stellar body in the current system. Coordinates are in [[Coordinate String|Coordinate Strings]] format.
```lua
for k, v in StarMap:GetBodies() do
  print(k, v) --> v is coordinates, k is null.
end
```

___

## `iterator StarMap:GetSystems()`

> Returns an iterator which goes over the coordinates of every solar system that the StarMap can see. Visible range is the same as the StarMap, 20x20 centered on your current location. Coordinates are in [[Coordinate String|Coordinate Strings]] format.
```lua
for k, v in StarMap:GetSystems() do
  print(k, v) --> v is coordinates, k is null.
end
```