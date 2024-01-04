## Table Cell :: [Box](./Box)

## Overview  <!-- omit in toc -->
The [`TD`](./Table-Row-Cell) widget defines a single cell within the `<TR/>` table row. 

## Attributes :: [Box](./Box) (inherited attributes)
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| data 	| Datasource| null 	| Datasource that delivers the table data | ✔ |
| pagesize 		| int 		| Total row count | Rows to show per page on a paged table | |
| paged 		| bool 		| true 	| Create the table as paged or not | |
| width 		| int 		| null 	| Width of table | ✔ |
| height 		| int 		| null 	| Height of table | ✔ |
| color 		| Color 	| Theme | Background color of table  | |
| bordercolor 	| Color 	| Theme | Color of table borders | |
| selectedcolor | Color 	| Theme | Color of selected row(s) | |
| selectedbordercolor | Color 	| Theme | Color of border on all cells in selected row(s) | |
| oncomplete 	| Event 	| n/a	| Event to trigger on complete | |
| pad 			| string 	| "proportionately" | Column Padding: none, first, last, evenly, proportionately | |
| sortbuttons 	| bool 		| true | Shows the sorting buttons on the column header | |
| scrollbuttons | bool 		| false | Shows the buttons to scroll the table | |
| scrollshadows | bool 		| false | Shows the shadows indicating scrollable area | |

### Other Documentation You May Find Useful
- [`<TABLE/>` - Table](./Table)
- [`<TH/>` - Table Header](./Table-Header)
- [`<TG/>` - Table Header Group](./Table-Group)
- [`<TR/>` - Table Row](./Table-Row)
- [`<TF/>` - Table Footer](./Table-Footer)
