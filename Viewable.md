## Viewable :: [Constrained](./Constrained)

## Overview
This is an inherited widget and cannot be instantiated directly using markup.

## Attributes :: [Constrained](./Constrained)
| Name            | Type   | Default  | Description | Req      |
|-----------------|--------|----------|-------------|----------|
| visible         | bool   | true     | Widget is visible or hidden | |
| margin, margins | double | 0        | The reserved space (pixels) on the onside of the widget. Can be a single value or a comma seperated list up up to 4 values (Top, Right, Bottom, Left) | |
| pad, padding   | double | 0        | The reserved space (pixels) on the inside of the widget. Can be a single value or a comma sperated list up up to 4 values (Top, Right, Bottom, Left) | |
| width           | int / %    | | The width of the widget expressed in pixels or as a percentage of its parent. |
| height          | int / %    | | The height of the widget expressed in pixels size or as a percentage of its parent. |
| maxwidth           | int / %   | Infinity | The maximum width of the widget. Used when width/height is a % or null.|
| maxheight          | int / %  |  Infinity | The maximum height of the widget. Used when width/height is a % or null. |
| minwidth           | int / %   | 0 | The minimum width of the widget. Used when width/height is a % or null. |
| minheight          | int / %   | 0 | The minimum height of the widget. Used when width/height is a % or null. |
| tip, tooltip        | string    |   | A convenience method used to specify a simple tooltip. See [Tooltip](./Tooltip)|
| data               | id        |   | The datasource id. When specified, the widget is treated as a "prototype" and for each row retuned in the data set, a corresponding widget is created usng the widget as a template. Used to create multiple children from the prototype child. |

## Properties :: [Constrained](./Constrained)
| Name            | Values | Description |
|-----------------|--------|-------------|
| visibleArea     | double   | Percent (0-100) of widget that is visible on screen              |
| visibleHeight   | double   | Percent (0-100) of the widget's height that is visible on screen |
| visibleWidth    | double   | Percent (0-100) of the widget's width that is visible on screen  |
| viewWidth       | double   | The width in screen pixels of the rendered widget  |
| viewheight      | double   | The height in screen pixels of the rendered widget  |
| viewx           | double   | The global x coordiate of the rendered widget  |
| viewy           | double   | The global y coordiate of the rendered widget  |

## Events :: [Constrained](./Constrained)
| Name            | Description |
|-----------------|-------------|
|                 |             | 

## Methods :: [Constrained](./Constrained)
| Name            | Type   | Description |
|-----------------|--------|-------------|
|                 |        |             |

## Attributes :: [Constrained](./Constrained)
| Name    | Type   | Default | Description                                                                   |
|---------|--------|------------------|-------------------------------------------------------------------------------|


## Attributes (alignment)
| Name            | Primary Attribute  | Description |
|-----------------|-------------|:--------|
| start           | halign, valign     | Aligns children at the start end of the axis. |
| end             | halign, valign | Aligns children at the end of the axis. |
| center          | halign, valign  | Aligns children in the center end of the axis. |

## Attributes (spacing)
| Name            | Primary Attribute  | Description |
|-----------------|-------------|:--------|
| between         | halign  |  Places the free space evenly between the children along the horizontal axis. |
| around          | halign   | Places the free space evenly between the children as well as half of that space before and after the first and last child along the horizontal axis.|
| evenly        | halign   | Places the free space evenly between the children as well as before and after the first and last child along the horizontal axis. |

## Attributes (decoration)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| color           | List: Colors   | transparent    |   The Color of the widget, takes hex, RGB, and color names. If given multiple values, a gradient will be applied using the first two comma separated values.  |
| start*           | Alignment | null |   Start alignment of the gradient. Must be the opposing value to end from the following pairs: 'top'/'bottom', 'left'/'right', 'topleft'/'bottomright', 'topright'/'bottomleft'.  |
| end*            | Alignment   | null |   End alignment of the gradient. Must be the opposing value to start from the following pairs: 'top'/'bottom', 'left'/'right', 'topleft'/'bottomright', 'topright'/'bottomleft'. |
| opacity         | double   | 0       |   The opacity of the widget and its children from 0.0-1.0.  |
| border | string | 'all'  |   Set sides of box to have a border, all, left, right, top, bottom & none  |
| bordercolor | Color   | transparent    |   The Color of the widget, takes hex, RGB, and color names.  |
| borderwidth | int | 2 |   The width of the border in logical pixels.  |
| blur | bool | false       |  The widget will blur itself and its children.  |
| elevation | int | 0 |   The elevation of the widget. when set, the shadow will be offset from the original size and position  |
| shadowx | Color   | 4    |   The x offset of the shadow with 0 being center. Negatives will move the shadow right.   |
| shadowy | Color   | -4 |   The y offset of the shadow with 0 being center. Negatives will move the shadow left.   |
| shadowcolor | Color   | grey |   The Color of the widgets shadow, takes hex, RGB, and color names.  |

###### ** `radius` can only be used with `border='all'` or `border='none'`



## Properties :: [Constrained](./Constrained)
| Name    | Type   | Default | Description                                                                   |
|---------|--------|------------------|-------------------------------------------------------------------------------|

## Methods :: [Constrained](./Constrained)
| Name    | Type   | Default | Description                                                                   |
|---------|--------|------------------|-------------------------------------------------------------------------------|
| onscreen(e)  | event |    | Event string "e" to execute when the widget appears on screen. See attributes `visibleArea`, `visibleHeight` and `visibleWidth` |
| offscreen(e)   | event | | Event string "e" to execute when the widget moves off the screen. See attributes `visibleArea`, `visibleHeight` and `visibleWidth` |


All visible widgets also take certain children that can enhance the function of that widget, such as animations or tooltips. 



### Other Links You May Find Useful:
- [Event](./Event)
- [Eval](./Eval)
- [Decorated Widget](./DecoratedWidget)
