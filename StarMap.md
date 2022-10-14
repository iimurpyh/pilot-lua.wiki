A part which displays information about solar systems and planet bodies within those systems.

## Table of contents
* [`iterator StarMap:GetBodies()`](#iterator-starmapgetbodies)
* [`iterator StarMap:GetSystems()`](#iterator-starmapgetsystems)

___

## `iterator StarMap:GetBodies()`

> Returns an iterator.
```lua
for k, v in StarMap:GetBodies() do
  print(k, v) --> v is coordinates, k is null.
end
```

___

## `iterator StarMap:GetSystems()`

> Returns an iterator.
```lua
for k, v in StarMap:GetSystems() do
  print(k, v) --> v is coordinates, k is null.
end
```