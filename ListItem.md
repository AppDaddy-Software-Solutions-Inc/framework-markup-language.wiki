## ITEM : [BOX](./Box)
The list `<ITEM/>` widget is used to define each item in the list or a prototype for lists tied to `data`. Each `ITEM` has a unique [`SCOPE`](./Databinding-Basics) allowing fields within an item the ability to reference (bind) to other widgets within the same row using the widgets id.

## Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| title | string |  | Used as the title for collapsable lists | |
| selectable | bool | true | If the item can be **"selected"** and referenced using the "selected" property of the list. | |
| post      | bool   | false| Every item in the grid is treated as an individual [&lt;FORM/&gt;](./Form). The [datasource](./datasource) specified in `post` is fired when `form.complete()` is executed.|  
| width           | int / % / auto   | | The width of the item expressed in pixels or as a percentage of its parent. To allow variable width item grids, set the first item's **width="auto"**. <br>**Note**: For large list's where **width="auto"**, scroll bar perfomance may experience "jank" |
| height          | int / % / auto   | | The height of the item expressed in pixels or as a percentage of its parent. To allow variable height item lists, set the first item's **height="auto"**. <br> **Note**: For large list's where **height="auto"**, scroll bar perfomance may experience "jank" |

## Properties
| Name            | Values | Default | Description |
|-----------------|--------|---------|-------------|
| selected        | bool   | false   | If item is selected |

## Events
| Name            | Description |
|-----------------|-------------|
| onclick  | A list of `;` seperated action(s) to execute when the item is clicked | 
| oninsert | A list of `;` seperated action(s) to execute after a new item is added to the list using the LIST's `insert()` method | 
| ondelete | A list of `;` seperated action(s) to execute afater the item is removed from the list using the LIST's `delete()` method | 

### Other Documentation You May Find Useful
- [`<LIST/>` - List](./List)


