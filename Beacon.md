## Overview  <!-- omit in toc -->
The [`BEACON`](./Filter) databroker is a custom URL that returns bluetooth beacon data that is read on the device. It can be accessed by using the url="beacon:\\\\LocalHost?" in the [DATABROKER] widget.

#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
		- [Parent:](#parent)
		- [Children:](#children)
- [Widget Attributes](#widget-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*fig. b*)](#fig-b)
	- [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`FILTER`](./Filter) is useful for removing data from a [Databrokers](./Databrokers) that is not useful or is hindering what you are integrating the data into.

#### Ideals:
 -

 - 

#### Restrictions: 
 - 


## Properties

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| filter | String | "" | Boolean expression to evaluate and filter against | ✔ |

## Examples


```xml
<DATA>
	<ROW>
		<NAME>Avery Alberton</NAME>
		<COUNTRY>United States</COUNTRY>
		<CITY>Chicago</CITY>
	</ROW>
	<ROW>
		<NAME>Ben Bordeau</NAME>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Kingston</CITY>
	</ROW>
	<ROW>
		<NAME>Davey Downie</NAME>
		<COUNTRY>United States</COUNTRY>
		<CITY>Rochester</CITY>
	</ROW>
	<ROW>
		<NAME>Jim Jaimison</NAME>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Ottawa</CITY>
	</ROW>
	<ROW>
		<NAME>Samantha Smith</NAME>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Kingston</CITY>
	</ROW>
</DATA>
```

###### (*fig. a*)


### Other Widgets You May Find Useful
- [Databrokers](./Databrokers)
- [`CALC`](./Calc)
- [`PIVOT`](./Pivot)
- [`SORT`](./Sort)