
## Overview

The `BOX` widget returns a box to hold its children. By default, the `BOX` has no aesthetic, but can configured with a border, elevation, gradient, radius and more. The widget, by default, lays its children out in a column configuration. This can be changed using the `layout=` attribute. If the `BOX` widget is not given a constraint, it will grow as large as it can within its constraints. If given the attribute `expand="false"`, the widget will shrink to its largest child.

<br/>



#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Data Attributes](#data-attributes)
- [Layout Attributes](#layout-attributes)
- [Decoration Attributes](#decoration-attributes)
				- [** `radius` can only be used with `border='all' or border='none'`](#-radius-can-only-be-used-with-borderall-or-bordernone)
- [Examples](#examples)
				- [(*a basic box with a border*)](#a-basic-box-with-a-border)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

- [Examples](#examples)
	
<br/>


## Usage
The BOX is a [`DECORATIVE WIDGET`] and a [`LAYOUT WIDGET`] used to hold multiple children in a specified layout, and to create aesthetic divisions in the UI. 

#### Ideals:
- To hold children.
- To create aesthetic boundaries. 
- To add a decorative wrapper.

#### Restrictions:
- If trying to create whitespace between widgets, or around individual widgets consider the [`PAD`] widget.
- An unbounded widget such as [`ROW`](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/ROW) or [`COL`](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/COLUMN) will force `BOX` to grow in the unbounded direction, even if `expand="false"`.
- If `layout=` `"row"` or `"col"`, the [`EXPAND`](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/EXPAND) widget can be used as a child of `BOX`.


<br/>
<br/>

## Data Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | String   | null   | The id of the widget used for databinding. |


## Layout Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| visible          | bool | true | If the widget is visible on the screen. |
| layout           | String | column | The layout of the children. Can be 'col', 'column', 'stack', 'row'. |
| expand          | Int    | true | If the widget expands to fill its parent, or shrinks to fit its children. |
| width           | Int / %    | null   | The width of the widget. |
| height          | Int / %    | null   | The height of the widget. |
| maxwidth           | Int    | Infinity | The maximum width of the widget. Used when width/height is a % or null.|
| maxheight          | Int   |  Infinity | The maximum height of the widget. Used when width/height is a % or null. |
| minwidth           | Int    | 0 | The minimum width of the widget. Used when width/height is a % or null. |
| minheight          | Int    | 0 | The minimum height of the widget. Used when width/height is a % or null. |
| center             | Bool |  false | The widgets children will be centered. `halign` and `valign` override this in their respective directions. |
| halign             | String | start | The horizontal alignment of the children. In all cases this can be 'start', 'top', 'end', 'bottom', 'center'. |
| valign             | String | start | The vertical alignment of the children. In all cases this can be 'start', 'top', 'end', 'bottom', 'center'. |
| wrap               | bool| false | If the children will wrap in the main axis direction instead of overflow when laid out in a row or column. |
| padd   | String Ints | 0 | Inner padding between the edge of the box and its children. Can be ints representing `all`, `horizontal, vertical` or `t,r,l,b`. |



## Decoration Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| border | String | 'all'  |   Set sides of container to have a border, all, left, right, top, bottom, none.  |
| color           | List: Colors   | transparent    |   The Color of the widget, takes hex, RGB, and color names. If given multiple values, a gradient will be applied using the first two comma separated values.  |
| start*           | Alignment | null |   Start alignment of the gradient. Must be the opposing value to end from the following pairs: 'top'/'bottom', 'left'/'right', 'topleft'/'bottomright', 'topright'/'bottomleft'.  |
| end*            | Alignment   | null |   End alignment of the gradient. Must be the opposing value to start from the following pairs: 'top'/'bottom', 'left'/'right', 'topleft'/'bottomright', 'topright'/'bottomleft'. |
| opacity         | Double   | 0       |   The opacity of the widget and its children from 0.0-1.0.  |
| border | String | 'all'  |   Set sides of container to have a border, all, left, right, top, bottom  |
| bordercolor | Color   | transparent    |   The Color of the widget, takes hex, RGB, and color names.  |
| borderwidth | int | 2 |   The width of the border in logical pixels.  |
| radius**     | List | 0       |   The radius of the border edge, set to greater of width/height to create a full circle. If comma seperated, the radius will be TR, BR, BL, TL |
| opacity         | Double   | 0       |   The opacity of the widget from 0.0-1.0.  |
| blur | bool | false       |  The widget will blur itself and its children.  |
| elevation | Int | 0 |   The elevation of the widget. when set, the shadow will be offset from the original size and position  |
| shadowx | Color   | 4    |   The x offset of the shadow with 0 being center. Negatives will move the shadow right.   |
| shadowy | Color   | -4 |   The y offset of the shadow with 0 being center. Negatives will move the shadow left.   |
| shadowcolor | Color   | grey |   The Color of the widgets shadow, takes hex, RGB, and color names.  |

###### ** `radius` can only be used with `border='all' or border='none'`

<br/>
<br/>


## Examples
<br/>

```xml
<FML>
    <BOX color="blue" width="50%" height="50%" center="true" border="all" radius="10">
       <TEXT value="Hello World!"/>
    </BOX>
</FML>
```
###### (*a basic box with a border*)

<br/>

For in-depth examples and full applications, [visit fml.dev](https://fml.dev/)!

<br/>
<br/>



### Other Widgets You May Find Useful:
- [ROW](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/ROW)
- [COLUMN](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/COLUMN)
- [STACK](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/STACK)
<br/>
<br/>
<br/>