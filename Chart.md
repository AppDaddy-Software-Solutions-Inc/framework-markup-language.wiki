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
| type | String | n/a | pie/cartesian, only required for pie charts | |
| showlegend | String | bottom | display legend (can be set false) top / bottom /left / right | |
| horizontal | bool | false | Swap the orientation of the axis (not for pie charts) | |
| animated | bool | false | animates the chart | |

## DataPoint Selection Binding
You can bind to the selected point data which updates each time a user selects a new data point by: `{mychartid.selected.mydatafieldkey}`

You can also bind to the selected series id with the data field key: `series` ex: `{mychartid.selected.series}` 

## Examples
See `Series` for example or [click here](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Series#examples)

### Other Widgets You May Find Useful:
- [XAXIS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis)
- [YAXIS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis)
- [SERIES](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Series)
