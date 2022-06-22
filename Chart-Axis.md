## Overview  <!-- omit in toc -->
[`AXIS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis) lets you control the view format for the x and y axis.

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
The [`XAXIS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis)/[`YAXIS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis) are required children of [`CHART`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart), it conveys the scope of the data within the chart to the user by giving visual control over how [`SERIES`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Series) data is plotted in relation to the axes.

#### Ideals:
 - Use `labelrotation` on the `XAXIS` when you have longer labels, recommended value being between -90(vertical) and -30. See example: [(*fig. a*)](#fig-a)  
 - Use an interval that gives the best balance between accuracy and readability, tested on small screens.

#### Restrictions: 
> `YAXIS` must be numeric `type="numeric"`.
> `XAXIS` with a type of date / time / datetime must have datetime formatted point data (ie: 2021-11-21T21:21:21)

#### Parent: 
[`CHART`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart)

#### Children:
N/a

## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| type | String | n/a | numeric/category or *date/time/datetime (only for `XAXIS`) |✔|
| interval | Int | calculated automatically | Numeric interval to space axis tick | |
| labelrotation | Int | 0 | Rotate the tick labels | |
| title | String | "" | Give the axis a title | |
| fontsize | Int | 15 | Axis title and label font size | |
| fontcolor | Color | grey | Axis title and label colour | |
| gridcolor | Color | grey | Axis tick and grid color | |
| minimum | Int | fit data | The value a numeric axis starts at | |
| maximum| Int | fit data | The value a numeric axis end at | |
| visibleminimum | Int | show all data | The minimum plot value to show on this axis| |
| visiblemaximum| Int | show all data | The maximum plot value to show on this | |

## Examples

###### (*fig. a*)
```xml
<CHART id="testchart" type="cartesian" databroker="DB1" backgroundcolor="#FFFF99" showlegend="false" legendcolor="black">
	<XAXIS type="category" title="X" fontsize="16" fontcolor="blue" gridcolor="black" interval="1" labelrotation="-45" />
	<YAXIS type="numeric" title="Y" fontsize="16" fontcolor="blue" gridcolor="blue" interval="2" /> 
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

###### (*img. a*)
Template: [(*fig. a*)](#fig-a)
![Chart](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/CHART-FIGB.png)

### Other Widgets You May Find Useful
- [`CHART`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart) 
- [`SERIES`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Series)

