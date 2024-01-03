## Table :: [Box](./Box)

## Overview  <!-- omit in toc -->
The [`TABLE`](./Table) widget is a datatable that sections data in cells contained by rows and sortable columns. Tables are the best way to display large amounts related data in a separated and comparable way that can be also sorted.

## Usage
The [`TABLE`](./Table) gives a functional way to show, compare and sort large amounts of simple data points. 
> A good use-case would be for weather data taken daily over the duration of a month, each data point is concise, a temperature value or a short string. In a table it can be sorted by date or temperature high-low/low-high or precipitation, etc. Easily allowing for comparison of all the days within the table.

#### Ideals:
 - Use `TABLE` to display large amounts of comparable data in a compact way
 - Try to consider other layout options for mobile as tables can be unwieldy on a small screen
 - `TABLE` does a prebuild to determine the column widths. Each child `CELL` in the first `DATAROW` is sized based on the width of the data. It works when all children are similar in width to each other, data that varies too much should be manually sized on the `HEADER` attribute `width`

#### Restrictions: 
- Returning a large amounts of data will cause slowdown, freezing or crashing on non-paged tables

> Checkout the [examples](#examples) below to see the how `TABLE` widget and its children build a dynamic table from a static template  

## Attributes :: [Box](./Box) (inherited attributes)
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| data 	   | Datasource|  | Nmaeof the datasource for building the table |  |
| pagesize | int       |  | Rows to show per page on a paged table. If not specified, all rows are displayed and lazy loaded | |

## Examples

All examples will use this dataset
<details>
	<summary> 
		click to expand
	</summary>
	
```xml
<DATA id="ppl">
	<VALUE>
		<![CDATA[
		<USERS>
			<USER>
				<name>Bob</name>
				<age>67</age>
				<sex>Male</sex>
				<city>Brockville</city>
				<job>Linesman</job>
				<company>Hydro One</company>
			</USER>
			<USER>
				<name>Carl</name>
				<age>43</age>
				<sex>Male</sex>
				<city>Prescott</city>
				<job>Accountant</job>
				<company>Facebook</company>
			</USER>
			<USER>
				<name>Rick</name>
				<age>84</age>
				<sex>Male</sex>
				<city>Ottawa</city>
				<job>Retired</job>
				<company>n/a</company>
			</USER>
			<USER>
				<name>Lenny</name>
				<age>34</age>
				<sex>Male</sex>
				<city>Springfield</city>
				<job>Engineer</job>
				<company>The Power Plant</company>
			</USER>
			<USER>
				<name>Morty</name>
				<age>14</age>
				<sex>Male</sex>
				<city>Vancouver</city>
				<job>Student</job>
				<company>UBC</company>
			</USER>
			<USER>
				<name>Birdperson</name>
				<age>111</age>
				<sex>Other</sex>
				<city>Birdville</city>
				<job>Retired</job>
				<company/>
			</USER>
			<USER>
				<name>Beth</name>
				<age>50</age>
				<sex>Female</sex>
				<city>Toronto</city>
				<job>Massage Therapist</job>
				<company>Namaste Physical Therapy</company>
			</USER>
			<USER>
				<name>Jerry</name>
				<age>55</age>
				<sex>Male</sex>
				<city>Philadelphia</city>
				<job>Salesman</job>
				<company>The Company</company>
			</USER>
			<USER>
				<name>Anne</name>
				<age>18</age>
				<sex>Female</sex>
				<city>Newark</city>
				<job>Pilot</job>
				<company>Air Canada</company>
			</USER>
			<USER>
				<name>Mario</name>
				<age>23</age>
				<sex>Male</sex>
				<city>Roma</city>
				<job>Plumber</job>
				<company>The Bros</company>
			</USER>
		</USERS>
		]]>
	</VALUE>
</DATA>
```
</details>

###### (*Table Template*)
```xml
    <TABLE id="tbl" data="ppl" paged="false" scrollshadows="true">
        <TH> <!-- Table Header -->
            <TD sort="name">
                <PADDING left="4">
                    <TEXT label="Name" />
                </PADDING>
            </TD>
            <TD sort="age,numeric">
                <PADDING left="4">
                    <TEXT label="Age" />
                </PADDING>
            </TD>
            <TD sort="sex">
                <PADDING left="4">
                    <TEXT label="Gender" />
                </PADDING>
            </TD>
            <TD sort="city">
                <PADDING left="4">
                    <TEXT label="City" />
                </PADDING>
            </TD>
            <TD sort="job">
                <PADDING left="4">
                    <TEXT label="Job" />
                </PADDING>
            </TD>
            <TD sort="company">
                <PADDING left="4">
                    <TEXT label="Company" />
                </PADDING>
            </TD>
        </TH>
        <TR id="datarow" selectedcolor="#EEEEFF" color="=((mod('{datarow.index}', 2)==0)?'#FCFCFF':'#FAFAFE')"> <!-- Table Row -->
            <TD selectedbordercolor="blue">
                <PADDING left="4">
                    <TEXT label="{data.name}"/>
                </PADDING>
            </TD>
            <TD selectedbordercolor="blue">
                <PADDING left="4">
                    <TEXT label="{data.age}"/>
                </PADDING>
            </TD>
            <TD selectedbordercolor="blue">
                <PADDING left="4">
                    <TEXT label="{data.sex}"/>
                </PADDING>
            </TD>
            <TD selectedbordercolor="blue">
                <PADDING left="4">
                    <TEXT label="{data.city}"/>
                </PADDING>
            </TD>
            <TD selectedbordercolor="blue">
                <PADDING left="4">
                    <TEXT label="{data.job}"/>
                </PADDING>
            </TD>
            <TD selectedbordercolor="blue">
                <PADDING left="4">
                    <TEXT label="{data.company}"/>
                </PADDING>
            </TD>
        </TR>
    </TABLE>
```

###### (*Image Example*)
![Table](https://fml.dev/images/docs/tablenonpaged.png)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/table-example1.xml)

### Other Documentation You May Find Useful
- [`TH (Table Header)`](./Table-Header)
- [`TR (Table Row)`](./Table-Row)
- [`TD (Table Cell)`](./Table-Cell)
- [`TF (Table Footer)`](./Table-Footer)

- [Datasources](./Datasources)  
- [`DATA`](./Data)

