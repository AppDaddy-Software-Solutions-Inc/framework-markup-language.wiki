## ITEM : [BOX](./Box)
The grid `<ITEM/>` widget is used to define each item in the grid or a prototype for grid's tied to `data`.

## Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| selectable | bool | true | If the item can be **"selected"** and referenced using the "selected" property of the grid | |

## Properties
| Name            | Values | Default | Description |
|-----------------|--------|---------|-------------|
| selected        | bool   | false   | If item is selected |

## Events
| Name            | Description |
|-----------------|-------------|
| onclick  | A list of `;` seperated action(s) to execute when the item is clicked | 
| oninsert | A list of `;` seperated action(s) to execute after a new item is added to the grid using the GRID's `insert()` method | 
| ondelete | A list of `;` seperated action(s) to execute afater the item is removed from the list using the GRID's `delete()` method | 

### Other Documentation You May Find Useful
- [`<GRID/>` - Grid](./Grid)


