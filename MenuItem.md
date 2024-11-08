## &lt;ITEM/> : [ViewableWidget](./ViewableWidget)

The menu &lt;ITEM/> widget is used to define each item in a [&lt;MENU/>](./Menu).

When a [&lt;MENU/>](./Menu) is tied to [data source](./DataSource), the first item &lt;ITEM/> is treated as ***prototype***.

Each &lt;ITEM/> in the [&lt;MENU/>](./Menu) has its own unique [scope](./Databinding-Basics). This allows fields within the item to reference (bind) to other widgets within the item by id.

&lt;ITEM/>'s can be created with or without child widgets. When no children are specified, the &lt;ITEM/> body is automatically created using the defined **attributes** below.

## Attributes 
(*Only when no child widgets are defined for the item*)
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| title    | string  |         | The item title | |
| subtitle | string  |         | The item sub-title | |
| fontcolor | string  |         | The item title and subtitle font color | |
| fontsize | string  |         | The item title and subtitle font size. Subtitle is 4 pixels less. | |
| icon     | string  |         | The item icon | |
| iconcolor | string  |         | The item icon color | |
| iconsize | string  |         | The item icon size | |
| url             | string |       | If provided, the url is opened (launched) when the item is selected. If an **onclick** event is defined, **url** is ignored.|

## Attributes 
| Name    | Type    | Default | Description | Req |
|---------|---------|-------------|-------------|:---:|
| width    | int     | 260/160 (web/mobile) | The width of the item expressed in pixels. The width of the first item is used to determine the number of items per row. For variable width items, consider using a [&lt;GRID/>](./Grid) |
| height   | int     | 260/160 (web/mobile) | The height of the item expressed in pixels. For variable height items, consider using a [&lt;GRID/>](./Grid) |

## Properties
| Name            | Values | Default | Description |
|-----------------|--------|---------|-------------|
| selected        | bool   | false   | If menu item is currently selected (active) |

## [Events](./Events)
| Name            | Description |
|-----------------|-------------|
| onclick  | A list of `;` separated [event](./Events)'s to [evaluate](./Eval) and execute when the button is clicked. If defined, **url** is ignored. | 

### Other Documentation You May Find Useful
- [&lt;MENU/>](./Menu)
- [&lt;GRID/>](./Grid)
- [&lt;LIST/>](./List)


