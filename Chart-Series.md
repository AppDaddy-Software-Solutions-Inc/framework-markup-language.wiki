## Overview  <!-- omit in toc -->
The [`SERIES`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Series) element depicts a dataset related to the [`XAXIS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis) and/or [`YAXIS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis) within a [`CHART`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart) element. The `SERIES` element is the most adjustable as it dynamically displays data within the Chart's Axes and has a variety of ways to output to the plot.


#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
			- [Cartesian Series Types:](#cartesian-series-types)
			- [Circular Series Types:](#circular-series-types)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
		- [Children:](#children)
- [Widget Attributes](#widget-attributes)
- [Examples](#examples)
	- [Series tooltips](#series-tooltips)
				- [(*img. 1a*)](#img-1a)
				- [(*fig. 1a*)](#fig-1a)
	- [Series types](#series-types)
				- [(*fig. 1b*)](#fig-1b)
		- [**fastline**](#fastline)
				- [(*img. 2b*)](#img-2b)
				- [(*fig. 2a*)](#fig-2a)
		- [**bar**](#bar)
				- [(*img. 2b*)](#img-2b-1)
				- [(*fig. 2b*)](#fig-2b)
		- [**stackedbar / percentstackedbar**](#stackedbar--percentstackedbar)
				- [(*img. 2c*)](#img-2c)
				- [(*fig. 2c*)](#fig-2c)
		- [**sidebar**](#sidebar)
				- [(*img. 2d*)](#img-2d)
				- [(*fig. 2d*)](#fig-2d)
		- [**plot**](#plot)
				- [(*img. 2e*)](#img-2e)
				- [(*fig. 2e*)](#fig-2e)
		- [**label**](#label)
				- [(*img. 2f*)](#img-2f)
				- [(*fig. 2f*)](#fig-2f)
		- [**line**](#line)
				- [(*img. 2g*)](#img-2g)
				- [(*fig. 2g*)](#fig-2g)
		- [**Area & Spline**](#Combination)
				- [(*img. 2h*)](#img-2h)
				- [(*fig. 2h*)](#fig-2h)
		- [**pie**](#pie)
				- [(*img. 3a*)](#img-3a)
				- [(*fig. 3a*)](#fig-3a)
		- [**doughnut**](#doughnut)
				- [(*img. 3b*)](#img-3b)
				- [(*fig. 3b*)](#fig-3b)
		- [**explodedpie**](#explodedpie)
				- [(*img. 3c*)](#img-3c)
				- [(*fig. 3c*)](#fig-3c)
		- [**explodeddoughnut**](#explodeddoughnut)
				- [(*img. 3d*)](#img-3d)
				- [(*fig. 3d*)](#fig-3d)
		- [**radialbar**](#radialbar)
				- [(*img. 3e*)](#img-3e)
				- [(*fig. 3e*)](#fig-3e)
	- [Chart Graphics](#chart-graphics)
				- [(*img. 1a*)](#img-1a-1)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
The [`SERIES`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Series) outputs a dataset plotting its X and Y data points within a [`CHART`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart) element. It has multiple settings to configure how it graphs the visual data for both cartesian and circle charts. When using multiple series within a cartesian chart they will be placed as layers with the first `SERIES` being the bottom layer and the last `SERIES` being the top layer.

##### Cartesian Series Types: 
- [`fastline` (*fig. 2a*)](#fig-2a)
- [`bar` (*fig. 2b*)](#fig-2b)
- [`stackedbar` (*fig. 2c*)](#fig-2c)
- [`percentstackedbar` (*fig. 2c*)](#fig-2c)
- [`sidebar` (*fig. 2d*)](#fig-2d)
- [`plot` (*fig. 2e*)](#fig-2e)
- [`label` (*fig. 2f*)](#fig-2f)
- [`line` (*fig. 2g*)](#fig-2g)
- [`area & spline` (*fig. 2h*)](#fig-2h)
##### Circular Series Types: 
- [`pie` (*fig. 3a*)](#fig-3a)
- [`doughnut` (*fig. 3b*)](#fig-3b)
- [`explodedpie` (*fig. 3c*)](#fig-3c)
- [`explodeddoughnut` (*fig. 3d*)](#fig-3d)
- [`radial` (*fig. 3e*)](#fig-3e)

#### Ideals:
 - Choose a series type that best displays the type of information supplied as a whole for all the series, or combine two types that show alternate data that correlates to each other. Avoid too many different series types.
 - Use a series type that fits the space of your graph and data, series with more data or labels should use less intrusive graphing styles to leave room for labels and small series should use larger styles to enhance readability of the data. 
 - Ambiguity should be kept to a minimum through legends and labels
 - Be conscious your data is visible with the ordering of series layers and place `label` series types last so they overlay the series they are mapping.
 - Consider using a custom `TOOLTIP` for labels that are too big.
 - Name each series so it can be clearly displayed in the legend.

#### Restrictions: 
> A circular type `CHART` may only have a single `SERIES` child and the `SERIES` must also be one of the circular types as defined above
> Series data sets must have a size of at least 2 {x, y} to plot from both axes
> The y axis (usually vertical) must be numeric data
> `SERIES` requires an assigned `databroker` attribute to reference and plot data, it should be the same as `CHART`'s

#### Children:
- `TOOLTIP` widget [(*fig. 1a*)](#fig-1a)


## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| type | String | "bar" | Sets the series type [*see figures `2*` and `3*`*](#fig-2a) |✔|
| name | String | "series#" | The display name of the series |✔|
| databroker | String | n/a | Databroker for the series |✔|
| x | Map | n/a | All the 'x' values to graph from a databroker's data rows |✔|
| y | Map | n/a | All the 'y' values to graph from a databroker's data rows |✔|
| labelled | Boolean | false | Allows a label to display on each point |✔|
| tooltips | Boolean | false | Allows a tooltip to popup on each point |✔|
| label | String | none | All the 'x' values to graph from a databroker's data rows | |
| color | Color | preset | Colors a series or each point with a color databroker | |
| size/stroke | Int | varies | Sets the size of a `plot` or `line` series | |
| animated | Boolean | false | Enables chart animation if applicable | |



## Examples

### Series tooltips

###### (*img. 1a*)
![Chart with Tooltips](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CHART-FIG1a.png)

###### (*fig. 1a*)
```xml
<CHART id="testchart" type="cartesian" databroker="DB1" backgroundcolor="grey" showlegend="false" legendcolor="black">	
	<XAXIS type="category" title="X"  fontsize="18" fontcolor="black" gridcolor="grey" />
	<YAXIS type="numeric"  title="Y" fontsize="18" fontcolor="black" gridcolor="grey" /> 
	<SERIES name="Line Series" type="line" databroker="DB1" x="{x}" y="{y}" color="red" />
	<SERIES name="Line Series" type="plot" databroker="DB1" x="{x}" y="{y}" color="red" size="8" />
	<SERIES name="Line Series" type="plot" databroker="DB1" x="{x}" y="{y}" color="white" size="6" tooltips="true">
		<TOOLTIP>
			<CARD height="80" width="80">
				<COLUMN>
					<TEXT>X: {x}</TEXT>
					<TEXT>Y: {y}</TEXT>
				</COLUMN>
			</CARD>
		</TOOLTIP>
	</SERIES>
</CHART> 
```

### Series types

###### (*fig. 1b*)

<details>
	<summary> 
		Fig 2* & 3* Dataset (DB1)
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

> All figures below are shown using this data for consistency.
 

-----

#### **fastline**

###### (*img. 2b*)
![Fastline chart w/ 2 series](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CHART-FIG2a.png)

###### (*fig. 2a*)
The fastline series is a type to use for chart series containing large datasets, it improves performance at the cost of interactivity and customization. A fastline chart should not contain any other attributes. 
```xml
	<SERIES name="line series 1" type="fastline" databroker="DB1" x="{x}" y="{y}" />
	<SERIES name="line series 2" type="fastline" databroker="DB1" x="{x}" y="{y2}" />
```

#### **bar**

###### (*img. 2b*)
![Barchart w/ 3 series across x value](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CHART-FIG2b.png)

###### (*fig. 2b*)
```xml
<SERIES name="Car: RR1" type="bar" databroker="DB1" x="{x3}" y="{y}" color="#e8c661" tooltips="true">
	<TOOLTIP>
		<CARD color="#EEffffff">
			<TEXT>
				<![CDATA[ Car: RR1 x: {x3} y: {y} ]]>
			</TEXT>
		</CARD>
	</TOOLTIP>
</SERIES>
<SERIES name="Car: RR2" type="bar" databroker="DB1" x="{x3}" y="{y2}" color="#e8a761" tooltips="true">
	<TOOLTIP>
		<CARD color="#EEffffff">
			<TEXT>
				<![CDATA[ Car: RR2 x: {x3} y: {y2} ]]>
			</TEXT>
		</CARD>
	</TOOLTIP>
</SERIES>
<SERIES name="Car: RR3" type="bar" databroker="DB1" x="{x3}" y="{x}" color="#d97b68" tooltips="true">
	<TOOLTIP>
		<CARD color="#EEffffff">
			<TEXT>
				<![CDATA[ Car: RR3 x: {x3} y: {x} ]]>
			</TEXT>
		</CARD>
	</TOOLTIP>
</SERIES>
```

#### **stackedbar / percentstackedbar**

###### (*img. 2c*)
![stackedbar / percentstackedbar](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CHART-FIG2c.png)

###### (*fig. 2c*)
```xml
<SERIES name="Medical" 				type="stackedbar" databroker="DB1" x="{x3}" y="{y}"/>
<SERIES name="Non-Parishable Food" 	type="stackedbar" databroker="DB1" x="{x3}" y="{y2}"/>
<SERIES name="Parishable Food" 		type="stackedbar" databroker="DB1" x="{x3}" y="{y3}"/>
<SERIES name="Upkeep" 				type="stackedbar" databroker="DB1" x="{x3}" y="{y}"/>
<SERIES name="Recreational" 		type="stackedbar" databroker="DB1" x="{x3}" y="{y2}"/>
<SERIES name="Entertainment" 		type="stackedbar" databroker="DB1" x="{x3}" y="{y3}"/>
```
```xml
<SERIES name="Medical" 				type="percentstackedbar" databroker="DB1" x="{x3}" y="{y}"/>
<SERIES name="Non-Parishable Food" 	type="percentstackedbar" databroker="DB1" x="{x3}" y="{y2}"/>
<SERIES name="Parishable Food" 		type="percentstackedbar" databroker="DB1" x="{x3}" y="{y3}"/>
<SERIES name="Upkeep" 				type="percentstackedbar" databroker="DB1" x="{x3}" y="{y}"/>
<SERIES name="Recreational"			type="percentstackedbar" databroker="DB1" x="{x3}" y="{y2}">
<SERIES name="Entertainment" 		type="percentstackedbar" databroker="DB1" x="{x3}" y="{y3}"/>
```

#### **sidebar**

###### (*img. 2d*)
![sidebar](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CHART-FIG2d.png)

###### (*fig. 2d*)
```xml
<SERIES name="Sunscreen" type="sidebar" databroker="DB1" x="{x3}" y="{y2}" />
<SERIES name="Tanning Oil" type="sidebar" databroker="DB1" x="{x3}" y="{y}" />
<SERIES name="Moisturizer" type="sidebar" databroker="DB1" x="{x3}" y="{x}" />
```
Axis setup is just like every other chart, sidebar will swap them the same as it does with the series x / y
```xml
<XAXIS type="category" title="Month"  fontsize="18" fontcolor="black" gridcolor="grey"/>
<YAXIS type="numeric"  title="Amount" fontsize="18" fontcolor="black" gridcolor="grey"/> 
```

#### **plot**

###### (*img. 2e*)
![plot](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CHART-FIG2e.png)

###### (*fig. 2e*)
```xml
<SERIES name="DataPlot1" type="plot" databroker="DB1" x="{x2}" y="{y2}" color="#292b40" size="15.0"/>
<SERIES name="DataPlot2" type="plot" databroker="DB1" x="{x}" y="{y3}" color="{color}" size="20.0"/>
```
Another good example utilizing plot in a mixed series chart can be see [here](#fig-2g)

#### **label**

###### (*img. 2f*)
![plot](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CHART-FIG2f.png)

###### (*fig. 2f*)
Plot series included in example for demonstration purposes
```xml
<SERIES name="Plot 1" type="plot" databroker="DB1" x="{x}" y="{y2}" color="#292929" size="10.0" />
<SERIES name="Label 1" type="label" databroker="DB1" x="{x}" y="{y2}" label="Y: {y2}" labelled="true" color="red" />
```

#### **line**

###### (*img. 2g*)
![plot](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CHART-FIG2g.png)

###### (*fig. 2g*)
Plot series included in example for demonstration purposes
```xml
<SERIES name="Line 1" type="line" databroker="DB1" x="{x}" y="{y}" color="red" />
<SERIES name="Plot 1" type="plot" databroker="DB1" x="{x2}" y="{y}" color="#222222" size="5.0" />
<SERIES name="Line 2" type="line" databroker="DB1" x="{x}" y="{y2}" color="blue" stroke="5.0" />
<SERIES name="Plot 2 Outline" type="plot" databroker="DB1" x="{x2}" y="{y2}" color="#000000" size="10.0" />
<SERIES name="Plot 2 Inline" type="plot" databroker="DB1" x="{x2}" y="{y2}" color="#ffffff" size="7.0" />
```
#### Combination
#### **Area and Spline**

###### (*fig. 2h*)
Plot series included in example for demonstration purposes
```xml
            <ROW>
                <CONTAINER width="50%" minwidth="400">
                    <CHART id="testchart" type="cartesian" databroker="DB1" backgroundcolor="#444444" showlegend="false" legendcolor="black">
                        <XAXIS type="category" title="Month" fontsize="16" fontcolor="#666666" gridcolor="#111111" interval="1" labelrotation="-45" />
                        <YAXIS type="numeric" title="Amount" fontsize="16" fontcolor="#666666" gridcolor="#111111" interval="5" />
                        <SERIES name="Area Series" type="area" databroker="DB1" x="{x3}" y="{y}" color="lightblue" stroke="1" />
                        <SERIES name="Plot Series" type="plot" databroker="DB1" x="{x3}" y="{y}" color="blue" size="4" />
                        <SERIES name="Spline Series" type="line" databroker="DB1" x="{x3}" y="{y2}" color="orange" />
                        <SERIES name="Plot Series" type="plot" databroker="DB1" x="{x3}" y="{y2}" color="orange" size="8" />
                        <SERIES name="Plot Series" type="plot" databroker="DB1" x="{x3}" y="{y2}" color="white" size="6" />
                    </CHART> 
                </CONTAINER>
                <CONTAINER width="50%" minwidth="400">
                    <CHART id="testchart" type="cartesian" databroker="DB1" backgroundcolor="#444444" showlegend="false" legendcolor="black">
                        <XAXIS type="category" title="Month" fontsize="16" fontcolor="#666666" gridcolor="#111111" interval="1" labelrotation="-45" />
                        <YAXIS type="numeric" title="Amount" fontsize="16" fontcolor="#666666" gridcolor="#111111" interval="5" />
                        <SERIES name="Bar Series" type="bar" databroker="DB1" x="{x3}" y="{y}" color="lightblue" />
                        <SERIES name="Plot Series" type="label" databroker="DB1" x="{x3}" y="{y}" color="blue" size="4" />
                        <SERIES name="Spline Series" type="spline" databroker="DB1" x="{x3}" y="{y}" color="orange" />
                        <SERIES name="Plot Series" type="plot" databroker="DB1" x="{x3}" y="{y}" color="orange" size="8" />
                        <SERIES name="Plot Series" type="plot" databroker="DB1" x="{x3}" y="{y}" color="white" size="6" />
                    </CHART> 
                </CONTAINER>
            </ROW>
```

###### (*img. 2h*)
![Area & Spline](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CHART-FIG2h.png)

#### **pie**

###### (*img. 3a*)
![plot](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CHART-FIG3a.png)

###### (*fig. 3a*)
```xml
<SERIES id="pie" name="Pie" type="pie" databroker="DB1" x="{x3}" y="{y}" />
```

#### **doughnut**

###### (*img. 3b*)
![plot](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CHART-FIG3b.png)

###### (*fig. 3b*)
```xml
<SERIES id="doughnut" name="Doughnut" type="doughnut" databroker="DB1" x="{x3}" y="{y}" />
```

#### **explodedpie**

###### (*img. 3c*)
![plot](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CHART-FIG3c.png)

###### (*fig. 3c*)
```xml
<SERIES id="explodedpie" name="Exploded Pie" type="explodedpie" databroker="DB1" x="{x3}" y="{y}" />
```

#### **explodeddoughnut**

###### (*img. 3d*)
![plot](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CHART-FIG3d.png)

###### (*fig. 3d*)
```xml
<SERIES id="explodeddoughnut" name="Exploded Doughnut" type="explodeddoughnut" databroker="DB1" x="{x3}" y="{y}" />
```

#### **radialbar**

###### (*img. 3e*)
![plot](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CHART-FIG3e.png)

###### (*fig. 3e*)
```xml
<SERIES id="radialbar" name="Radial Bar" type="radialbar" databroker="DB1" x="{x3}" y="{y}" />
```


### Chart Graphics

###### (*img. 1a*)
![Image Example of a complete chart](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CHART-FIGA.png)


### Other Widgets You May Find Useful:
- [CHART](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart)
- [XAXIS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis)
- [YAXIS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis)