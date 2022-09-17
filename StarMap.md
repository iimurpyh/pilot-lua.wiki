A part which displays information about solar systems and planet bodies within those systems.

## Table of contents
* [`[Body] StarMap:GetBodies()`](#body-starmapgetbodies)
* [`[System] StarMap:GetSystems()`](#system-starmapgetsystems)

___

## `[Body] StarMap:GetBodies()`

> Returns an iterator.
```lua
for k, v in StarMap:GetBodies() do
  print(k, v) -- v is coordinates, k is null.
end
```

___

## `[System] StarMap:GetSystems()`

> Returns an iterator.
```lua
for k, v in StarMap:GetSystems() do
  print(k, v)
end
```