## Filter expression

The filter textbox on the furni list and grid pages allow you to filter furni by name.

![Screenshot_2024-10-29_18 47 49](https://github.com/user-attachments/assets/5d6e7353-c2fe-47ce-b79b-0a842d3b3ff9)

However, you can also provide an expression to filter furni based on its properties by entering `where:` followed by the expression.

Here you can see that with `where: state = 1`, only the lamps that are turned on are shown in the list:

![Screenshot_2024-10-29_18 50 10](https://github.com/user-attachments/assets/459b7a6d-e0a1-4f3e-a5b9-725705dc33c2)

You can filter by both name and expression by specifying the name before `where:`, for example, `lamp where: state = 1`.

This allows you to perform more advanced actions on furniture. For example, to turn on all lamps that are currently off, you can filter by `lamp where: state = 0`, press `Ctrl+A` to select all items in the list, then right click and select "Toggle". Each lamp should then be switched on and removed from the list because they no longer match the filter.

### Filter fields

Below is a list of fields that you can filter on. The field names are case insensitive.

* `Id`: The unique ID of the item.
* `Type`: The type of the item. May be `"floor"` or `"wall"`.
* `Kind`: The kind or furni type ID of the item.
* `Identifier`: The identifier or furni class name of the item, e.g. `"rainbow_ltd21_dragonlamp"`.
* `Variant`: The variant of the item. Used for posters, e.g. `"501"` specifies the Jolly Roger poster.
* `Name`: The name of the item.
* `Description`: The description of the item.
* `IsHidden`: Whether the item is hidden client-side.
* `IsFloorItem`, `IsWallItem`: Whether the item is a floor or wall item.
* `Owner`: The name of the owner of the item.
* `OwnerId`: The ID of the owner of the item.
* `State`: The state of the item for stateful furniture such as doors, gates, lamps, etc.
* `Data`: The string value of the "stuff data" attached to the item.

#### Floor item fields

* `X`, `Y`, `Z`: The X, Y and Z coordinates.
* `Dir`: The direction of the floor item. (0-7)
* `LTD`: The limited series number of the item, if it is a limited edition rare.

#### Wall item fields

* `WX`, `WY`: The wall X and Y coordinates.
* `LX`, `LY`: The offset X and Y coordinates.
* `IsLeft`, `IsRight`: Whether the item is on the left or right wall.

## Area filter

The area button next to the filter textbox allows you to select an area in the room to filter furni by clicking the 2 opposing corner tiles of the area. Clicking the button again clears the area filter.

## Filter refresh

The filter refresh button to the far right is only enabled when an area or expression filter is active. By default, the dynamic filter is refreshed automatically. However, you can turn this off by clicking the drop-down button and unchecking "Auto-refresh". The expression will only be evaluated when you change it, a furni is placed or removed from the room, or when you explicitly click the refresh button. This can be helpful if many furni in the room are updating frequently.