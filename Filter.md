## Overview  <!-- omit in toc -->
The [`FILTER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Filter) is a child of [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker) that filters the data returned by removing rows that do not match the `filter` attribute specifications.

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
The [`FILTER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Filter) is useful for removing data from a [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker) that is not useful or is hindering what you are integrating the data into.

#### Ideals:
 - `FILTER`s should be used only if you can not modify the `DATABROKER` data structure/source, ex: 
 getting data from an API, if you have modification access it is more efficient to modify the API for your call in most cases.

 - `FILTER` is useful for limiting external `DATABROKER` calls, ex: 
 An API returns a large set of data back. All of it is needed for a function of the page but one of the functions only needs a subset of that data. Rather than making another large API call instead create a `DATABROKER` from the former and filter out the data needed for this function. 

#### Restrictions: 
> The filter can only filter fields in the data using boolean expressions with comparison operators

#### Parent: 
[`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker)

#### Children:
None

## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| filter | String | "" | Boolean expression to evaluate and filter against | ✔ |

## Examples

All examples will use this example data from this endpoint: `api.web/data`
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
[Filter API Call](#Examples)
```xml
<DATABROKER id="db1">
	<URL><![CDATA[api.web/data]]></URL>
	<FILTER filter="'{COUNTRY}' == 'Canada'" />
</DATABROKER>
```

returns

```xml
<DATA>
	<ROW>
		<NAME>Ben Bordeau</NAME>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Kingston</CITY>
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

###### (*fig. b*) 
[Filter a Databroker](#fig-a)
```xml
<DATABROKER id="db2">
	<URL><![CDATA[databroker://db1]]></URL>
	<FILTER filter="'{CITY}' == 'Kingston'" />
</DATABROKER>
```

returns

```xml
<DATA>
	<ROW>
		<NAME>Ben Bordeau</NAME>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Kingston</CITY>
	</ROW>
	<ROW>
		<NAME>Samantha Smith</NAME>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Kingston</CITY>
	</ROW>
</DATA>
```


### Other Widgets You May Find Useful
- [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker)
- [`CALC`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Calc)
- [`PIVOT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Pivot)
- [`SORT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Sort)
