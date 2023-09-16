A part which can be used to get information about far away places.

## Table of contents

### Methods
* [`RegionInfo Telescope:GetCoordinate()`](#coordinateinfo-telescopegetcoordinate)
* [`void Telescope:WhenRegionLoads()`](#void-telescopewhenregionloadscallback)

___

## `CoordinateInfo Telescope:GetCoordinate()`

> Gets the [[RegionInfo]] of the telescope's configured coordinates. Coordinates are provided in [[Coordinate String|Coordinate Strings]] format.

___

## `void Telescope:WhenRegionLoads(callback)`

> Calls the function when a region loads into the telescope.
```lua
function callback(regionData)
    print(regionData)
end

local Telescope = GetPartFromPort(1, "Telescope")
Telescope:WhenRegionLoads(callback)

Telescope.Coordinates = "0, 0, 0, 0, false"
Telescope.Coordinates = "0, 0, 0, 1, false"

-- callback is called twice
```