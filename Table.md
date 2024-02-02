## <TABLE/> : [BOX](./Box)

## Overview  <!-- omit in toc -->
The [`<TABLE/>`](./Table) is used to display data in a tabular format. Tables are the best way to display large amounts related data in a separated and comparable way that can be also sorted.

> Checkout the [examples](#examples) below to see the how `TABLE` widget and its children build a dynamic table from a static template  

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| data 	          | Datasource| | Name of the table's datasource. |  |
| pagesize        | int       | | Rows to show per page. If not specified, all rows are displayed on a single scrollable page | |
| menu            | bool      | true | Show the menu button for each header cell. Note, indivdual header cells may override this | |
| sortable        | bool      | true | All header cells are sortable. Indivdual header cells may override this and must have a `sort` defined| |
| resizeable      | bool      | true | All header cells are resizeable. Indivdual header cells may override this |
| editable        | bool      | false | All header cells are editable. Indivdual header cells may override this |
| shadow          | bool      | false | Show shadow on the table |
| showbusy        | bool      | true | Show the busy indicator by default while the table is building or the asscoaited datasource is retrieving data |
| textsize        | int       | 12   | The default text size for header and row cells. Note, this only applies for simple grid cells. Grid cells defined using custom FML widgets ignore this setting and rfender as defined |
| textcolor       | color     | true | The default text color for header and row cells `<TD/>`. Note, this only applies for simple grid cells widfth defined `field=""` attributes. Grid cells defined using custom FML markup widgets ignore this value |

## Examples

We will use the [`<TESTDATA/>`](./TESTDATA) datasouce for all of the our examples.

```xml
<TESTDATA id="ds1" rows="200"/>
```
which returns a random set of 200 user rows as follows:

```xml
<USERS>
 <USER>
    <index>0<index>
    <rights>16<rights>
    <user>john.doe56</user>
    <first>John<first>
    <last>Doe</last>
    <age>42</age>
    <city>New York</city>
    <occupation>Banker<occupation>
    <company>Chase Manhatten<company>
    <email>john.doe56@gmail.com<email>
 </USER>
 <USER>
    <index>1<index>
    <rights>8<rights>
    <user>jane.doe12</user>
    <first>Jane<first>
    <last>Doe</last>
    <age>22</age>
    <city>Miami</city>
    <occupation>Software Engineer<occupation>
    <company>Microsoft<company>
    <email>jane.doe12@gmail.com<email>
 </USER>
</USERS>
```
###### (*Example 1*)
This is the simplest example where all data in the datasource will be displayed. 

```xml
<FML>
    <TESTDATA id="ds1"/>
    <TABLE id="tbl" data="ds1"/>
</FML>
```

###### (*Image Example*)
![Table](https://fml.dev/images/docs/table-example1.png)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/table-example1.xml)

###### (*Example 2*)
Here is that same example using the [`<NOROWS/>`](./Table-NoRows) element to show a table body when there is no data. This is handy when building the table from a dynamic data source like [`<GET/>`](./Get). In this example, we have simply set `rows="0" on the [`<TESTDATA/>`](./TestData) widget.

```xml
<FML>
    <TESTDATA id="ds1" rows="0"/>	
    <TABLE data="ds1" margin="10" >
      <NOROWS center="true">
        <ICON color="red" size="96" icon="search_off_outlined"/>
	<TEXT value="No Data"/>
      </NOROWS>
    </TABLE>	
</FML>
```

###### (*Image Example*)
![Table](https://fml.dev/images/docs/table-example2.png)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/table-example2.xml)

### Other Documentation You May Find Useful
- [`<TH/>` - Table Header](./Table-Header)
- [`<TR/>` - Table Row](./Table-Row)
- [`<TF/>` - Table Footer](./Table-Footer)
- [`DATASOURCE` - Data Sources](./DataSources)
