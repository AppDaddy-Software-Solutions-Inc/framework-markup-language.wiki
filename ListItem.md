## ITEM : [BOX](./Box)
The list `<ITEM/>` widget is used to define each item in the list or a prototype for lists tied to `data`. Each `ITEM` has a unique [`SCOPE`](./Databinding-Basics) allowing fields within an item the ability to reference (bind) to other widgets within the same row using the widgets id.

## Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| title | string |  | Used as the title for collapsable lists | |
| selectable | bool | true | If the item can be **"selected"** and referenced using the "selected" property of the list. | |
| post      | bool   | false| The [DATASOURCE](./datasource) that is used to save the data when the form is completed. Every item is treated as a [FORM](./form)|  
| width           | int / %    | | The width of the list item expressed in pixels or as a percentage of its parent. Note, for large horizontal list's, scroll performance can be greatly improved by setting a fixed width on the item. |
| height          | int / %    | | The height of the list item expressed in pixels size or as a percentage of its parent. Note, for large vertical list's, scroll performance can be greatly improved by setting a fixed height on the item.|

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


