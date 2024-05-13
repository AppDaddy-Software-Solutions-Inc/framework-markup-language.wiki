## TG : [BOX](./Box)
The `<TD/>` table header group widget is used to define the table header groups. Table header groups can contain can contain one or more [`<TD/>`](./Table-Header-Cell) or [`<TG/>`](./Table-Header-Group) child cells.  Table header groups can also contain other widgets for display (typically `TEXT` and `ICON` widets.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| sortable        | bool      | | All header cells are sortable. Note, indivdual header cells may override this and must have a `sort` defined| |
| resizeable      | bool      | | All header cells are resizeable. Note, indivdual header cells may override this |
| editable        | bool      | | All header cells are editable. Note, indivdual header cells may override this |
| resize          | string    | normal | Defines how column resizing shares space with adjacent siblings. Possible values are "none", "normal" and "pushpull" |
| filter          | bool      | | Show column filter inputs for each header cell. Note, indivdual header cells may override this | |

### Other Documentation You May Find Useful
- [`<TABLE/>` - Table](./Table)
- [`<TH/>` - Table Header](./Table-Header)
- [`<TD/>` - Table Header Data](./Table-Header-Data)
- [`<TR/>` - Table Row](./Table-Row)
- [`<TF/>` - Table Footer](./Table-Footer)

