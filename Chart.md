## Overview  <!-- omit in toc -->
The [`CHART`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart) framework element displays a graphical representation of a dataset. 


#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
		- [Children:](#children)
- [Widget Attributes](#widget-attributes)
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
> Multi series graphs must be `type="cartesian"`

> Series data sets must be of at least size 2 {x, y} to plot

> The y axis (usually vertical) must be numeric

> Requires [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker) child(ren) or a global scope `DATABROKER` set as the `databroker` attribute on the chart

> Requires both a [`XAXIS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis) and a [`YAXIS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis) child

> Requires [`SERIES`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Series) child(ren)

#### Children:
- [XAXIS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis)
- [YAXIS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis)
- [SERIES](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Series)
- [POSITIONED](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Positioned)


## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| type | String | cartesian | can be either 'cartesian' or 'circle' chart type|✔|
| databroker | String | n/a | Databroker for chart |✔|
| showlegend | Boolean | true | display legend |✔|
| legendcolor | Color | black | legend colour | |
| legendposition | String | bottom | legend position | |
| backgroundcolor | Color | transparent | Plot background color |✔|
| backgroundimage | Asset | n/a | Plot background image | |
| disablezoom | Boolean | false | prevents zooming | |



## Examples

Databroker for examples
<details>
	<summary> 
		DB1 return dataset (click to expand)
	</summary>

	```xml
	<SET>
		<DATA>
			<x>1</x> <x2>1</x2> <x3>December</x3> <y>10</y> <y2>2</y2> <y3>45</y3> 	<label>label-1</label>	<category>A</category> <color>#bcf1e2</color>	<tooltip><CARD color="#EEffffff" elevation="20"><TEXT>tooltip-1</TEXT></CARD></tooltip>
		</DATA>
		<DATA>
			<x>2</x> <x2>2</x2> <x3>January</x3> <y>3</y> <y2>6</y2> <y3>40</y3>	<label>label-2</label>	<category>A</category> <color>#ae2fbc</color>	<tooltip><CARD color="#EEffffff" elevation="20"><TEXT>tooltip-2</TEXT></CARD></tooltip>	
		</DATA>
		<DATA>
			<x>3</x> <x2>3</x2> <x3>February</x3> <y>5</y> <y2>10</y2> <y3>35</y3>	<label>label-3</label>	<category>B</category> <color>#2cebaf</color>	<tooltip><CARD color="#EEffffff" elevation="20"><TEXT>tooltip-3</TEXT></CARD></tooltip>	
		</DATA>
		<DATA>
			<x>4</x> <x2>4</x2> <x3>March</x3> <y>6</y> <y2>12</y2> <y3>30</y3> 	<label>label-4</label>	<category>B</category> <color>#afbea2</color>	<tooltip><CARD color="#EEffffff" elevation="20"><TEXT>tooltip-4</TEXT></CARD></tooltip>	
		</DATA>
		<DATA>
			<x>5</x> <x2>5</x2> <x3>April</x3> <y>7</y> <y2>14</y2> <y3>35</y3> 	<label>label-5</label>	<category>C</category> <color>#cef34a</color>	<tooltip><CARD color="#EEffffff" elevation="20"><TEXT>tooltip-5</TEXT></CARD></tooltip>	
		</DATA>
		<DATA>
			<x>6</x> <x2>6</x2> <x3>May</x3> <y>9</y> <y2>18</y2> <y3>20</y3> 		<label>label-6</label>	<category>D</category> <color>#1ab21b</color>	<tooltip><CARD color="#EEffffff" elevation="20"><TEXT>tooltip-6</TEXT></CARD></tooltip>	
		</DATA>
		<DATA>
			<x>7</x> <x2>7</x2> <x3>June</x3> <y>7</y> <y2>14</y2> <y3>15</y3> 		<label>label-7</label>	<category>E</category> <color>yellow</color>	<tooltip><CARD color="#EEffffff" elevation="20"><TEXT>tooltip-7</TEXT></CARD></tooltip>	
		</DATA>
		<DATA>
			<x>8</x> <x2>8</x2> <x3>July</x3> <y>10</y> <y2>20</y2> <y3>10</y3> 	<label>label-8</label>	<category>F</category> <color>orange</color>	<tooltip><CARD color="#EEffffff" elevation="20"><TEXT>tooltip-8</TEXT></CARD></tooltip>	
		</DATA>
		<DATA>
			<x>9</x> <x2>9</x2> <x3>August</x3>	<y>13</y> <y2>26</y2> <y3>5</y3> 	<label>label-9</label>	<category>G</category> <color>red</color>		<tooltip><CARD color="#EEffffff" elevation="20"><TEXT>tooltip-9</TEXT></CARD></tooltip>	
		</DATA>
	</SET>
	```
</details>

###### (*fig. a*)
Basic Cartesian Chart Wrapper
```xml
<CHART id="graph-A" type="cartesian" databroker="DB1" showlegend="true" legendcolor="green" backgroundcolor="#cdcfd1">
    <XAXIS ... />
    <YAXIS ... />
    <SERIES ... />
    <SERIES ... />
</CHART>
```

###### (*fig. b*)
Example of a full chart, for visualization see [*img. b*](#img-b)
Chart:
```xml
<CHART id="testchart" type="cartesian" databroker="DB1" backgroundcolor="#FFFF99" showlegend="false" legendcolor="black">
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
![Image Example of a complete chart](https://github.com/AppDaddy-Software-Solutions-Inc/CORE-Wiki/blob/main/doc/img/CHART-FIGA.png)

###### (*img. b*)
![Image Example of a complete chart](https://github.com/AppDaddy-Software-Solutions-Inc/CORE-Wiki/blob/main/doc/img/CHART-FIGB.png)


<!--
A brief comment on the code / image displayed, with the figure number above for reference purposes. 
-->
 



### Other Widgets You May Find Useful:
- [XAXIS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis)
- [YAXIS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis)
- [SERIES](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Series)
