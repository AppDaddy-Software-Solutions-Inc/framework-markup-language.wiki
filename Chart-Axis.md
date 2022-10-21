## Overview  <!-- omit in toc -->
[`AXIS`](./Chart-Axis) lets you control the view format for the x and y axis.

#### Table of Contents <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
		- [Parent:](#parent)
		- [Children:](#children)
- [Widget Attributes](#widget-attributes)
- [Examples](#examples)
	- [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`XAXIS`](./Chart-Axis)/[`YAXIS`](./Chart-Axis) are required children of [`CHART`](./Chart), it conveys the scope of the data within the chart to the user by giving visual control over how [`SERIES`](./Chart-Series) data is plotted in relation to the axes.

#### Ideals:
 - Use `labelrotation` on the `XAXIS` when you have longer labels, recommended value being between -90(vertical) and -30. See example: [(*fig. a*)](#fig-a)  

#### Restrictions: 
> `YAXIS` must be numeric `type="numeric"`.
> `XAXIS` with a type of date / time / datetime must have datetime ISO 8601 formatted point data (ie: 2021-11-21T21:21:21)

#### Parent: 
[`CHART`](./Chart)

#### Children:
n/a

## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| type | string | XAXIS: category / YAXIS: numeric | numeric/category or *date/time/datetime (only for `XAXIS`) | |
| format | string | n/a | ISO 8601 (only for `XAXIS` when date/time/datetime) | |
| labelrotation | int | 0 | Rotate the tick labels | |
| title | string | "" | Give the axis a title | |

## Examples

See [`SERIES`](./Chart-Series#examples) for examples.

### Other Widgets You May Find Useful
- [`CHART`](./Chart) 
- [`SERIES`](./Chart-Series)

