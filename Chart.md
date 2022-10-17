## Overview  <!-- omit in toc -->
The [`CHART`](./Chart) framework element displays a graphical representation of a dataset. 


#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
		- [Children:](#children)
- [Widget Attributes](#widget-attributes)
- [DataPoint Selection Binding](#datapoint-selection-binding)
- [Examples](#examples)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
The [`CHART`](./Chart) outputs a graph displaying X and Y data points in a range of visual configurations. It also has a built in [`STACK`](./Stack) so you can place widgets on a overlay layer using [`POSITIONED`](./Positioned) wrapper from within `<CHART />` tags. [(*fig. b*)](#fig-b)

#### Ideals:
 - Choose a chart type that best displays the type of information supplied
 - Data should be comparable or informative when displayed
 - Ambiguity should be kept to a minimum through legends and labels

#### Restrictions: 
> type="pie" is required for pie charts, pie charts can only have 1 series

> Stacked/Grouped Bar charts only work if every series is type='bar' and the X Axis type must be category 

> Series data sets must be of at least size 2 {x, y} to plot

> The y axis (sometimes referred to as the measure axis and usually vertical) must be numeric

> Requires both an [`XAXIS`](./Chart-Axis) and a [`YAXIS`](./Chart-Axis) child

> Requires [`SERIES`](./Chart-Series) child(ren)

#### Children:
- [XAXIS](./Chart-Axis)
- [YAXIS](./Chart-Axis)
- [SERIES](./Chart-Series)
- [POSITIONED](./Positioned)


## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| id | String | n/a | id of the chart |✔|
| type | String | n/a | pie/cartesian, only required for pie charts | |
| showlegend | String | bottom | display legend (can be set false) top / bottom /left / right | |
| horizontal | bool | false | Swap the orientation of the axis (not for pie charts) | |
| animated | bool | false | animates the chart | |

## DataPoint Selection Binding
You can bind to the selected point data which updates each time a user selects a new data point by: `{mychartid.selected.mydatafieldkey}`

You can also bind to the selected series id with the data field key: `series` ex: `{mychartid.selected.series}` 

## Examples
See [`SERIES`](./Chart-Series#examples) for examples.

### Other Widgets You May Find Useful:
- [XAXIS/YAXIS](./Chart-Axis)
- [SERIES](./Chart-Series)
