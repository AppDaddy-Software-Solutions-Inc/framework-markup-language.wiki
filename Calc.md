## Overview  <!-- omit in toc -->
The [`CALC`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Calc) is a child of [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker) that runs a calculation on the data that returns another data point to each row.

#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
		- [Parent:](#parent)
		- [Children:](#children)
- [Widget Attributes](#widget-attributes)
- [Operation List](#operation-list)
				- [eval operation note](#eval-operation-note)
- [Examples](#examples)
				- [(*fig. 1*)](#fig-1)
				- [(*fig. 2*)](#fig-2)
				- [(*fig. 3*)](#fig-3)
				- [(*fig. 4*)](#fig-4)
				- [(*fig. 5*)](#fig-5)
				- [(*fig. 6*)](#fig-6)
				- [(*fig. 7*)](#fig-7)
	- [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`CALC`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Calc)provides immense functionality on numeric data from the [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker) by running a calculation on every row and then adding it to each data set returned, expanding the useful data.

#### Ideals:
 - Use the `precision` attribute on final calculations / visible values where appropriate
 - For calculations involving order of operations it is best practice to include brackets ( ) regardless of necessity.

#### Restrictions: 
> Like with all operational children of `DATABROKER`, they execute in order so you need to be aware that if you execute an operation on a data field created by a `CALC`, that it is in fact already created above. See [fig. 7](#fig-7) for a working example of this.

#### Parent: 
[`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker)

#### Children:
None

## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| operation | String | null | Calculation to perform, see [operations](#Operation-List) | ✔ |
| target | String | null | New data key in each row to assign the calculation to | ✔ |
| source | String | null | Data key to perform the operation on[*](#eval-operation-note) | ✔ |
| precision | Int | null | Round the calculation precision value from the decimal, see [fig. 4](#fig-4)| |

## Operation List

- SUM: The sum of the source from each datarow, see [fig. 1](#fig-1)
- AVG: The Average of the source from each datarow, see [fig. 2](#fig-2)
- MIN: The minimum source value of each datarow, see [fig. 3](#fig-3)
- MAX: The maximum source value of each datarow, see [fig. 4](#fig-4)
- COUNT: The datarow count where source value is present, see [fig. 5](#fig-5)
- EVAL: An eval statement acting as the source for each datarow, see [fig. 6](#fig-6)

###### eval operation note

The eval operation uses an evaluation statement as the source instead of a data key.

## Examples

All examples will use this example data from this endpoint: `api.web/cities/nearby`
```xml
<DATA>
	<ROW>
		<POPULATION>17800000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Montreal</CITY>
	</ROW>
	<ROW>
		<POPULATION>990000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Ottawa</CITY>
	</ROW>
	<ROW>
		<POPULATION>2930000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Toronto</CITY>
	</ROW>
</DATA>
```

###### (*fig. 1*)

`sum`
```xml
<DATABROKER id="DB1" autoexecute="false">
	<URL><![CDATA[api.web/cities/nearby]]></URL>
	<CALC target="TOTAL" source="POPULATION" operation="sum"/>
</DATABROKER>
```

<details><summary>Show fig. 1 `DATABROKER`</summary>

```xml
<DATA>
	<ROW>
		<POPULATION>17800000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Montreal</CITY>
		<TOTAL>5700000</TOTAL>
	</ROW>
	<ROW>
		<POPULATION>990000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Ottawa</CITY>
		<TOTAL>5700000</TOTAL>
	</ROW>
	<ROW>
		<POPULATION>2930000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Toronto</CITY>
		<TOTAL>5700000</TOTAL>
	</ROW>
</DATA>
```

</details>

###### (*fig. 2*) 

`avg`
```xml
<DATABROKER id="DB1" autoexecute="false">
	<URL><![CDATA[api.web/cities/nearby]]></URL>
	<CALC target="AVERAGEPOP" source="POPULATION" operation="avg"/>
</DATABROKER>
```

<details><summary>Show fig. 2 `DATABROKER`</summary>

```xml
<DATA>
	<ROW>
		<POPULATION>17800000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Montreal</CITY>
		<AVERAGEPOP>1900000</AVERAGEPOP>
	</ROW>
	<ROW>
		<POPULATION>990000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Ottawa</CITY>
		<AVERAGEPOP>1900000</AVERAGEPOP>
	</ROW>
	<ROW>
		<POPULATION>2930000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Toronto</CITY>
		<AVERAGEPOP>1900000</AVERAGEPOP>
	</ROW>
</DATA>
```

</details>

###### (*fig. 3*) 

`min`
```xml
<DATABROKER id="DB1" autoexecute="false">
	<URL><![CDATA[api.web/cities/nearby]]></URL>
	<CALC target="LOWESTPOP" source="POPULATION" operation="min"/>
</DATABROKER>
```

<details><summary>Show fig. 3 `DATABROKER`</summary>

```xml
<DATA>
	<ROW>
		<POPULATION>17800000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Montreal</CITY>
		<LOWESTPOP>990000</LOWESTPOP>
	</ROW>
	<ROW>
		<POPULATION>990000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Ottawa</CITY>
		<LOWESTPOP>990000</LOWESTPOP>
	</ROW>
	<ROW>
		<POPULATION>2930000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Toronto</CITY>
		<LOWESTPOP>990000</LOWESTPOP>
	</ROW>
</DATA>
```

</details>

###### (*fig. 4*) 

`max`
```xml
<DATABROKER id="DB1" autoexecute="false">
	<URL><![CDATA[api.web/cities/nearby]]></URL>
	<CALC target="HIGHESTPOP" source="POPULATION" operation="max" precision="-6"/>
</DATABROKER>
```
*note the -6 precision rounds like so 2930000 -> 2.930000 -> 3 -> 3000000
<details><summary>Show fig. 4 `DATABROKER`</summary>

```xml
<DATA>
	<ROW>
		<POPULATION>17800000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Montreal</CITY>
		<HIGHESTPOP>3000000</HIGHESTPOP>
	</ROW>
	<ROW>
		<POPULATION>990000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Ottawa</CITY>
		<HIGHESTPOP>3000000</HIGHESTPOP>
	</ROW>
	<ROW>
		<POPULATION>2930000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Toronto</CITY>
		<HIGHESTPOP>3000000</HIGHESTPOP>
	</ROW>
</DATA>
```

</details>

###### (*fig. 5*) 
Everyone datarow that contains a <POPULATION /> field will be counted
`count`
```xml
<DATABROKER id="DB1" autoexecute="false">
	<URL><![CDATA[api.web/cities/nearby]]></URL>
	<CALC target="ROWCOUNT" source="POPULATION" operation="count"/>
</DATABROKER>
```

<details><summary>Show fig. 5 `DATABROKER`</summary>

```xml
<DATA>
	<ROW>
		<POPULATION>17800000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Montreal</CITY>
		<ROWCOUNT>3</ROWCOUNT>
	</ROW>
	<ROW>
		<POPULATION>990000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Ottawa</CITY>
		<ROWCOUNT>3</ROWCOUNT>
	</ROW>
	<ROW>
		<POPULATION>2930000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Toronto</CITY>
		<ROWCOUNT>3</ROWCOUNT>
	</ROW>
</DATA>
```

</details>

###### (*fig. 6*) 

`eval`
```xml
<DATABROKER id="fig6" autoexecute="false">
	<URL><![CDATA[api.web/cities/nearby]]></URL>
	<CALC target="GROWTH_20PERCENT" source="{POPULATION} * 1.2" operation="EVAL" />
</DATABROKER>
```

<details><summary>Show fig. 6 `DATABROKER`</summary>

```xml
<DATA>
	<ROW>
		<POPULATION>17800000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Montreal</CITY>
		<GROWTH_20PERCENT>2136000</GROWTH_20PERCENT>
	</ROW>
	<ROW>
		<POPULATION>990000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Ottawa</CITY>
		<GROWTH_20PERCENT>1188000</GROWTH_20PERCENT>
	</ROW>
	<ROW>
		<POPULATION>2930000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Toronto</CITY>
		<GROWTH_20PERCENT>3516000</GROWTH_20PERCENT>
	</ROW>
</DATA>
```

</details>

###### (*fig. 7*) 
Using `DATABROKER id="fig6"` [fig. 6](#fig-6) as the starting point for `DATABROKER id="fig7"`, we will expand upon those datarows using sequenced operations.
Combining sequences of operations allows you to use previous `CALC`s within a later operation as shown below.
```xml
<DATABROKER id="fig7" autoexecute="false">
	<URL><![CDATA[databroker://fig6]]></URL>
	<CALC target="GROWTH_20PERCENT_W_INFLUX" source="{GROWTH_20PERCENT} + 135500" operation="EVAL" />
	<CALC target="GROWTH_PERCENTAGE_INC_INFLUX" source="(({GROWTH_20PERCENT_W_INFLUX} / {POPULATION}) - 1) * 100" operation="EVAL" precision="2" />
	<CALC target="AVERAGE_PERCENTAGE_GROWTH_INC_INFLUX" source="GROWTH_PERCENTAGE_INC_INFLUX" operation="avg" precision="0"/>
</DATABROKER>
```

<details><summary>Show fig. 7 `DATABROKER`</summary>

```xml
<DATA>
	<ROW>
		<POPULATION>1780000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Montreal</CITY>
		<GROWTH_20PERCENT>2136000</GROWTH_20PERCENT>
		<GROWTH_20PERCENT_W_INFLUX>2271500</GROWTH_20PERCENT_W_INFLUX>
		<GROWTH_PERCENTAGE_INC_INFLUX>27.61</GROWTH_PERCENTAGE_INC_INFLUX>
		<AVERAGE_PERCENTAGE_GROWTH_INC_INFLUX>28</AVERAGE_PERCENTAGE_GROWTH_INC_INFLUX>
	</ROW>
	<ROW>
		<POPULATION>990000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Ottawa</CITY>
		<GROWTH_20PERCENT>1188000</GROWTH_20PERCENT>
		<GROWTH_20PERCENT_W_INFLUX>1323500</GROWTH_20PERCENT_W_INFLUX>
		<GROWTH_PERCENTAGE_INC_INFLUX>33.67</GROWTH_PERCENTAGE_INC_INFLUX>
		<AVERAGE_PERCENTAGE_GROWTH_INC_INFLUX>28</AVERAGE_PERCENTAGE_GROWTH_INC_INFLUX>
	</ROW>
	<ROW>
		<POPULATION>2930000</POPULATION>
		<COUNTRY>Canada</COUNTRY>
		<CITY>Toronto</CITY>
		<GROWTH_20PERCENT>3516000</GROWTH_20PERCENT>
		<GROWTH_20PERCENT_W_INFLUX>3651500</GROWTH_20PERCENT_W_INFLUX>
		<GROWTH_PERCENTAGE_INC_INFLUX>24.62</GROWTH_PERCENTAGE_INC_INFLUX>
		<AVERAGE_PERCENTAGE_GROWTH_INC_INFLUX>28</AVERAGE_PERCENTAGE_GROWTH_INC_INFLUX>
	</ROW>
</DATA>
```

</details>

### Other Widgets You May Find Useful
- [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker)
- [`FILTER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Filter)
- [`PIVOT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Pivot)
- [`SORT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Sort)
