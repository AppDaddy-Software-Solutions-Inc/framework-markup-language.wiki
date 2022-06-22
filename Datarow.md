## Overview  <!-- omit in toc -->
The [`DATAROW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Datarow) widget is a required child of [`TABLE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Table) and is used to create each internal row, which is the parent of each [`CELL`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Cell).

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
The [`DATAROW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Datarow) is mostly a stylistic child of table for setting style 

#### Ideals:
 - Setup how you want your rows to look for example if you want alternating colored rows see the use of a `mod` within a `eval` function in [fig. a](#fig-a) on the `color` attribute.

#### Restrictions: 
> Applies attributes to every row, evals can be used to handle cases for separate rows but if you need a more granular solution consider [`CELL`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Cell)

#### Parent: 
- [`TABLE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Table)

#### Children:
- [`POSTBROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Postbroker)

## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| id | String | n/a | id of the rows | |
| visible | Bool | true | visibility of the rows | |
| color 		| Color 	| Theme | Background color of rows  | |
| selectedcolor | Color 	| Theme | Color of selected row(s) | |
| bordercolor 	| Color 	| Theme | Color of row borders | |

## Examples

All examples will use this example data from this endpoint: `api.web/users`
```xml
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
		<job>Scientist</job>
		<company>Science Inc.</company>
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
		<company>That School There</company>
	</USER>
	<USER>
		<name>Birdperson</name>
		<age>111</age>
		<sex>Male</sex>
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
```

###### (*fig. a*)
Image example, see [img. a](#img-a)
```xml
<TABLE databroker="users" paged="false">
	<DATAROW id="datarow" selectedcolor="#EEEEFF" color="=((mod('{datarow.index}', 2)==0)?'#E0E0FF':'#EAEAFE')" bordercolor="purple"/>
	<DATACOLUMN sort="name" width="85">
		<HEADER><TEXT label="Name" /></HEADER>
		<CELL selectedbordercolor="blue">
			<TEXT label="{name}"/>
		</CELL>
	</DATACOLUMN>
	<DATACOLUMN sort="age" width="60">
		<HEADER><TEXT label="Age" /></HEADER>
		<CELL selectedbordercolor="blue">
			<TEXT label="{age}"/>
		</CELL>
	</DATACOLUMN>
	<DATACOLUMN sort="sex" width="80">
		<HEADER><TEXT label="Sex" /></HEADER>
		<CELL selectedbordercolor="blue">
			<TEXT label="{sex}"/>
		</CELL>
	</DATACOLUMN>
	<DATACOLUMN sort="city" width="100">
		<HEADER><TEXT label="City" /></HEADER>
		<CELL selectedbordercolor="blue">
			<TEXT label="{city}"/>
		</CELL>
	</DATACOLUMN>
	<DATACOLUMN sort="job" width="100">
		<HEADER><TEXT label="Job" /></HEADER>
		<CELL selectedbordercolor="blue">
			<TEXT label="{job}"/>
		</CELL>
	</DATACOLUMN>
	<DATACOLUMN sort="company" width="175">
		<HEADER><TEXT label="Company" /></HEADER>
		<CELL selectedbordercolor="blue">
			<TEXT label="{company}"/>
		</CELL>
	</DATACOLUMN>
</TABLE>
```

###### (*img. a*)
![Datarow](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/DATAROW-FIGA.png)

### Other Widgets You May Find Useful
- [`TABLE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Table)
- [`CELL`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Cell)
- [`DATACOLUMN`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Datacolumn)
- [`DATAFOOTER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Datafooter)
