## Overview  <!-- omit in toc -->
The [`TABLE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Table) widget is a datatable that sections content in cells contained by rows and sortable columns. Tables are the best way to display large amounts related data in a separated and comparable way that can be also sorted.

#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
		- [Parent:](#parent)
		- [Children:](#children)
- [Widget Attributes](#widget-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
	- [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`TABLE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Table) gives a functional way to show, compare and sort large amounts of simple data points. A good example is weather data taken for a year, each data point is small, a temperature value or a short string but when put into a table it can be sorted by date, temperature high or temperature low all in the same table. If you need something for larger/non comparable data consider a [`GRID`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Grid) which offers more layout options to suit.

#### Ideals:
 - Use `TABLE` to display large amounts of comparable data in a compact way

#### Restrictions: 
> `TABLE` has a limited layout style, keep in mind each child `CELL` of [`DATAROW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Datarow) is sized by the largest piece of data. It requires all children to conform to each other and assimilate in size, data that varies too much should be handled before building a the widget.

#### Parent: 
Any

#### Children:
- [`DATACOLUMN`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Filter)
- [`DATAFOOTER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Pivot)
- [`DATAROW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Sort)

## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| databroker 	| Databroker| null 	| Databroker that delivers the table data | ✔ |
| pagesize 		| Int 		| Total row count | Rows to show per page on a paged table | |
| paged 		| Bool 		| true 	| Create the table as paged or not | |
| width 		| Int 		| null 	| Width of table | ✔ |
| height 		| Int 		| null 	| Height of table | ✔ |
| color 		| Color 	| Theme | Background color of table  | |
| selectedcolor | Color 	| Theme | Color of selected row(s) | |
| selectedbordercolor | Color 	| Theme | Color of border on all cells in selected row(s) | |
| bordercolor 	| Color 	| Theme | Color of table borders | |
| borderwidth 	| n/a 		| n/a	| * In Development | |
| oncomplete 	| Event 	| n/a	| Event to trigger on complete | |
| margin 		| Int 		| 24	| * In Development | |
| pad 			| String 	| "proportionately" | Column Padding: none, first, last, evenly, proportionately | |
| sortbuttons 	| Bool 		| true | Shows the sorting buttons on the column header | |
| scrollbuttons | Bool 		| false | Shows the buttons to scroll the table | |
| scrollshadows | Bool 		| false | Shows the shadows indicating scrollable area | |

## Examples

All examples will use this example data from this endpoint: `api.web/users`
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

###### (*fig. a*)
Image example, see [img. a](#img-a)
```xml
<TABLE id="tbl" data="ppl" paged="false" scrollshadows="true" pad="none">
	<TH> <!-- Table Header -->
		<TD sort="name">
			<PADDING left="4">
				<TEXT label="Name" />
			</PADDING>
		</TD>
		<TD sort="age">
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
				<TEXT label="{name}"/>
			</PADDING>
		</TD>
		<TD selectedbordercolor="blue">
			<PADDING left="4">
				<TEXT label="{age}"/>
			</PADDING>
		</TD>
		<TD selectedbordercolor="blue">
			<PADDING left="4">
				<TEXT label="{sex}"/>
			</PADDING>
		</TD>
		<TD selectedbordercolor="blue">
			<PADDING left="4">
				<TEXT label="{city}"/>
			</PADDING>
		</TD>
		<TD selectedbordercolor="blue">
			<PADDING left="4">
				<TEXT label="{job}"/>
			</PADDING>
		</TD>
		<TD selectedbordercolor="blue">
			<PADDING left="4">
				<TEXT label="{company}"/>
			</PADDING>
		</TD>
	</TR>
</TABLE>
```

###### (*img. a*)
![Table](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/TABLE-FIGA.gif)

### Other Widgets You May Find Useful
- [`CELL`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Cell)
- [`DATACOLUMN`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Datacolumn)
- [`DATAFOOTER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Datafooter)
- [`DATAROW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Datarow)
