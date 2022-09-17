A part used to store information for microcontrollers.

## Table of contents

### Methods
* [`void Disk:ClearDisk()`](#void-diskcleardisk)
* [`void Disk:Write(string key, string value)`](#void-diskwritestring-key-string-data)
* [`string Disk:Read(string key)`](#string-diskreadstring-key)
* [`dictionary Disk:ReadEntireDisk()`](#dictionary-diskreadentiredisk)
___

## `void Disk:ClearDisk()`

> Wipes the disk clean.

___

## `void Disk:Write(string key, string data)`

> Writes `data` to the field `key` inside a disk.

___

## `string Disk:Read(string key)`

> Returns any data in the `key` field.

___

## `dictionary Disk:ReadEntireDisk()`

> Returns all data as a dictionary.