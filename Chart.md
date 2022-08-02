## Overview  <!-- omit in toc -->
The [`CHART`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart) framework element displays a graphical representation of a dataset. 


#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
		- [Children:](#children)
- [Widget Attributes](#widget-attributes)
- [DataPoint Selection Binding](#datapoint-selection-binding)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*fig. b*)](#fig-b)
				- [(*fig. c*)](#fig-c)
				- [(*img. a*)](#img-a)
				- [(*img. b*)](#img-b)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
The [`CHART`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart) outputs a graph displaying X and Y data points in a range of visual configurations. It also has a built in [`STACK`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Stack) so you can place widgets on a overlay layer using [`POSITIONED`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Positioned) wrapper from within `<CHART />` tags. [(*fig. b*)](#fig-b)

#### Ideals:
 - Choose a chart type that best displays the type of information supplied
 - Data should be comparable or informative when displayed
 - Ambiguity should be kept to a minimum through legends and labels

#### Restrictions: 
> type="pie" is required for pie charts, pie charts can only have 1 series

> Stacked/Grouped Bar charts only work if every series is type='bar' and the X Axis type must be category 

> Series data sets must be of at least size 2 {x, y} to plot

> The y axis (sometimes referred to as the measure axis and usually vertical) must be numeric

> Requires both an [`XAXIS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis) and a [`YAXIS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis) child

> Requires [`SERIES`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Series) child(ren)

#### Children:
- [XAXIS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis)
- [YAXIS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis)
- [SERIES](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Series)
- [POSITIONED](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Positioned)


## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| id | String | n/a | id of the chart |✔|
| type | String | n/a | pie/cartesian, leave blank unless pie | |
| showlegend | String | bottom | display legend (can be set false) top / bottom /left / right | |
| horizontal | bool | false | Swap the orientation of the axis | |
| animated | bool | false | animates the chart | |

## DataPoint Selection Binding
You can bind to the selected point data which updates each time a user selects a new data point by: `{mychartid.selected.mydatafieldkey}`

You can also bind to the selected series id with the data field key: `series` ex: `{mychartid.selected.series}` 

## Examples

Databroker for examples
<details>
	<summary> 
		DB1 DATA (click to expand)
	</summary>

	```xml
<DATA id="DB1" autoexecute="true">
	<VALUE>
		<![CDATA[<SET>
			<COORD>
				<x>1</x> <x2>January</x2> <x3>2010-07-20 20:18:04Z</x3> <y>3</y> <y2>1</y2>	
			</COORD>
			<COORD>
				<x>2</x> <x2>February</x2> <x3>2011-07-20 20:18:04Z</x3> <y>5</y> <y2>3</y2>
			</COORD>
			<COORD>
				<x>3</x> <x2>March</x2> <x3>2012-07-20 20:18:04Z</x3> <y>4</y> <y2>2</y2>
			</COORD>
			<COORD>
				<x>4</x> <x2>April</x2> <x3>2013-07-20 20:18:04Z</x3> <y>8</y> <y2>6</y2>
			</COORD>
			<COORD>
				<x>5</x> <x2>May</x2> <x3>2014-07-20 20:18:04Z</x3> <y>7</y> <y2>9</y2>
			</COORD>
			<COORD>
				<x>6</x> <x2>June</x2> <x3>2015-07-20 20:18:04Z</x3> <y>7</y> <y2>5</y2>
			</COORD>
			<COORD>
				<x>7</x> <x2>July</x2> <x3>2016-07-20 20:18:04Z</x3> <y>10</y> <y2>8</y2>
			</COORD>
			<COORD>
				<x>8</x> <x2>August</x2> <x3>2017-07-20 20:18:04Z</x3> <y>11</y> <y2>13</y2>
			</COORD>
			<COORD>
				<x>9</x> <x2>September</x2> <x3>2018-07-20 20:18:04Z</x3> <y>10</y> <y2>8</y2>
			</COORD>
			<COORD>
				<x>10</x> <x2>October</x2> <x3>2019-07-20 20:18:04Z</x3> <y>9</y> <y2>7</y2>
			</COORD>
			<COORD>
				<x>11</x> <x2>November</x2> <x3>2020-07-20 20:18:04Z</x3> <y>11</y> <y2>9</y2>
			</COORD>
			<COORD>
				<x>12</x> <x2>December</x2> <x3>2021-07-20 20:18:04Z</x3> <y>14</y> <y2>12</y2>
			</COORD>
		</SET>]]>
	</VALUE>
</DATA>
	```
</details>

###### (*fig. a*)
Basic Cartesian Chart Wrapper
```xml
<CHART id="testbarchart" showlegend="bottom">
	<XAXIS type="time" format="yyyy/MM/dd" title="Date" labelrotation="-45" fontsize="14" fontcolor="#666666" gridcolor="#3a3a3a" interval="1" />
	<YAXIS type="numeric" title="Amount" fontsize="14" fontcolor="#666666" gridcolor="#3a3a3a" interval="2" />
	<SERIES id="s1" name="Bar Time Series 1" type="bar" data="DB1" x="{data.x3}" y="{data.y}" color="lightblue" stroke="1" labeled="true" />
	<SERIES id="s2" name="Bar Time Series 2" type="bar" data="DB1" x="{data.x3}" y="{data.y2}" color="blue" stroke="1" />
</CHART>
```

###### (*fig. b*)
Example of a full chart, for visualization see [*img. b*](#img-b)
Chart:
```xml
<CHART id="testchart" type="cartesian" backgroundcolor="#FFFF99" showlegend="false" legendcolor="black">
	<XAXIS type="category" title="X"  fontsize="18" fontcolor="blue" gridcolor="black" interval="1" labelrotation="-45" />
	<YAXIS type="numeric"  title="Y" fontsize="18" fontcolor="blue" gridcolor="blue" interval="2" /> 
	<SERIES name="Line Series" type="line" databroker="DB1" x="{x3}" y="{y}" color="red" />
	<SERIES name="Line Series" type="plot" databroker="DB1" x="{x3}" y="{y}" color="red" size="8" />
	<SERIES name="Line Series" type="plot" databroker="DB1" x="{x3}" y="{y}" color="white" size="6" tooltips="true">
		<TOOLTIP>
			<CARD height="80" width="80">
				<COLUMN>
					<TEXT>X: {x}</TEXT>
					<TEXT>Y: {y}</TEXT>
				</COLUMN>
			</CARD>
		</TOOLTIP>
	</SERIES>		
	<POSITIONED top="10" right="10">
		<BUTTON id="resetzoom" type="icon" onclick="zoom('reset')">
			<ICON color="#aa999999" icon="zoom_out_map" size="28" />
			<TEXT label="Reset" color="#aa999999" size="12"/>
		</BUTTON>
	</POSITIONED>
</CHART>
```

###### (*fig. c*)
Utilizing Chart's Stack we can position a 'zoom-to-full' button
```xml
<CHART>
    ...
	<POSITIONED top="10" right="10">
		<BUTTON id="resetzoom" type="icon" onclick="zoom('reset')">
			<ICON color="#aaeeeeee" icon="zoom_out_map" size="28" />
			<TEXT label="Reset" color="#aaeeeeee" size="12"/>
		</BUTTON>
	</POSITIONED>
</CHART>
```

###### (*img. a*)
![Image Example of a complete chart](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CHART-FIGA.png)

###### (*img. b*)
![Image Example of a complete chart](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CHART-FIGB.png)


<!--
A brief comment on the code / image displayed, with the figure number above for reference purposes. 
-->
 



### Other Widgets You May Find Useful:
- [XAXIS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis)
- [YAXIS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis)
- [SERIES](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Series)
