## &lt;ITEM/> : [ViewableWidget](./ViewableWidget)

The menu &ltITEM/> widget is used to define each item in a [&ltMENU/>](./Menu).

When a [&ltMENU/>](./Menu) is tied to [data source](./DataSource), the first item &ltITEM/> is treated as ***prototype***.

Each &ltITEM/> in the [&ltMENU/>](./Menu) has its own unique [scope](./Databinding-Basics). This allows fields within the item to reference (bind) to other widgets within the item by id.

&ltITEM/>'s can be created with or without child widgets. Whne no children are defined, a default &ltITEM/> body is constructed using the defined **attributes**.

## Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| <h3>Only applies for items with no defined children</h3> |
| title    | string  |         | The item's title. Only applies when no children are defined | |
| subtitle | string  |         | The item's sub-title. Only applies when no children are defined | |
| icon     | string  |         | The item's display icon. Only applies when no children are defined | |
| iconcolor | string  |         | The item's display icon color. Only applies when no children are defined | |
| width    | int     | 260<br>160 (mobile) | The width of the item expressed in pixels. The width of the first item is used to determine the number of items per row. For variable width items, consider using a [&lt;GRID/>](./Grid) |
| height   | int     | 260<br>160 (mobile) | The height of the item expressed in pixels. For variable height items, consider using a [&lt;GRID/>](./Grid) |

## Properties
| Name            | Values | Default | Description |
|-----------------|--------|---------|-------------|
| selected        | bool   | false   | If menu item is currently selected (active) |

## Events
| Name            | Description |
|-----------------|-------------|


### Other Documentation You May Find Useful
- [&lt;MENU/>](./Menu)
- [&lt;GRID/>](./Grid)
- [&lt;LIST/>](./List)


