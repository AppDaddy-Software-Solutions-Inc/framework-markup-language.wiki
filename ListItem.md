## &lt;ITEM/> : [&lt;BOX/>](./Box)
The &lt;ITEM/> widget is used to define items in a &lt;LIST/>(./List) or as a prototype &lt;ITEM/> for dynamic lists that are tied to a [data source](./DataSource). 

Each &lt;ITEM/> created in the list has its own unique [scope](./Databinding-Basics). This allows widgets within the each &lt;ITEM/> to have similar **id**'s to widgets defined in other &lt;ITEM/>'s.

Every &lt;ITEM/> in a &lt;LIST/>(./List) is a &lt;FORM/>(./Form) by default.


## Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| selectable | bool | true | If the &lt;ITEM/> can be **"selected"** by clicking or tapping on it. The current **selected** &lt;ITEM/> of the [&lt;LIST/&gt;](./List) can be referenced using the [&lt;LIST/&gt;](./List)'s **selected** property. | |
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
| oninsert | A list of `;` seperated action(s) to execute after a new item is added to the list using the &lt;LIST/>(./List)'s **insert()** method | 
| ondelete | A list of `;` seperated action(s) to execute afater the item is removed from the list using the &lt;LIST/>(./List)'s **delete()** method | 

### Other Documentation You May Find Useful
- [`<LIST/>` - List](./List)


