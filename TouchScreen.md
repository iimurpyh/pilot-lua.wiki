A variant of [[Screen]] which can handle mouse input and track player cursors. Inherits [[Screen]].

## Table of contents
* [`Cursor TouchScreen:GetCursor()`](#cursor-touchscreengetcursor)
* [`Cursor TouchScreen:GetCursors()`](#cursor-touchscreengetcursors)

___

## `Cursor TouchScreen:GetCursor()`

> Returns the active [[Cursor]] on the TouchScreen.

## `Cursor TouchScreen:GetCursors()`

> Returns all [[Cursor]]s on the TouchScreen.

## `Event "CursorMoved" (Cursor cursor)`

> Fired when a player moves their cursor on the screen.

## `Event "CursorPressed" (Cursor cursor)`

> Fired when a player left clicks on the screen.
> `Pressed` will always be true.

## `Event "CursorReleased" (Cursor cursor)`

> Fired when a player releases the left click button on the screen.
> `Pressed` will always be false.