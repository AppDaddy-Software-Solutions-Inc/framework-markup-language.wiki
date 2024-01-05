## TR :: [Box](./Box)

The [`TR`](./Table-Row) widget defines a row in either the table header or table body.

## Attributes :: [Box](./Box)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| menu            | bool      | | Show the menu button for each header cell. Note, indivdual header cells may override this | |
| sortable        | bool      | | All header cells are sortable. Note, indivdual header cells may override this and must have a `sort` defined| |
| resizeable      | bool      | | All header cells are resizeable. Note, indivdual header cells may override this |
| editable        | bool      | | All header cells are editable. Note, indivdual header cells may override this |
| resize          | string    | normal | Defines how fields shared resize space with their adjacent siblings. Possible values are "none", "normal" and "pushpull" |

## Properties :: [Box](./Box)
| Name            | Values | Default | Description |
|-----------------|--------|---------|-------------|

## Events :: [Box](./Box)
| Name            | Description |
|-----------------|-------------|

## Methods :: [Inherited](./Inherited)
| Name            | Type   | Description |
|-----------------|--------|-------------|


    oncomplete  = Xml.get(node: xml, tag: 'oncomplete');
    onclick     = Xml.get(node: xml, tag: 'onclick');
    postbrokers = Xml.attribute(node: xml, tag: 'postbroker');
    onInsert    = Xml.get(node: xml, tag: 'onInsert');
    onDelete    = Xml.get(node: xml, tag: 'onDelete');

### Other Documentation You May Find Useful
- [`<TABLE/>` - Table](./Table)
- [`<TH/>` - Table Header](./Table-Header)
- [`<TD/>` - Table Row Data](./Table-Row-Cell)
- [`<TF/>` - Table Footer](./Table-Footer)