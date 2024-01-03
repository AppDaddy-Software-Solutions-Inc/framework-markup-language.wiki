## Viewable :: [Widget](./Widget)

## Overview
This is an inherited widget and cannot be instantiated directly using markup.

## Attributes :: [Widget](./Widget)
| Name            | Type   | Default  | Description | Req      |
|-----------------|--------|----------|-------------|----------|
| visible         | bool   | true     | Widget is visible or hidden | |
| width           | int / %    | | The width of the widget expressed in pixels or as a percentage of its parent. |
| height          | int / %    | | The height of the widget expressed in pixels size or as a percentage of its parent. |
| maxwidth        | int / %    | Infinity | The maximum width of the widget. Used when width/height is a % or null.|
| maxheight       | int / %    | Infinity | The maximum height of the widget. Used when width/height is a % or null. |
| minwidth        | int / %    | 0 | The minimum width of the widget. Used when width/height is a % or null. |
| minheight       | int / %    | 0 | The minimum height of the widget. Used when width/height is a % or null. |
| margin, margins | double | 0        | The reserved space (pixels) on the onside of the widget. Can be a single value or a comma seperated list up up to 4 values (Top, Right, Bottom, Left) | |
| pad, padding   | double | 0        | The reserved space (pixels) on the inside of the widget. Can be a single value or a comma sperated list up up to 4 values (Top, Right, Bottom, Left) | |
| tip, tooltip        | string    |   | A convenience method used to specify a simple tooltip. See [Tooltip](./Tooltip)|
| data               | id        |   | The datasource id. When specified, the widget is treated as a "prototype" and for each row retuned in the data set, a corresponding widget is created usng the widget as a template. Used to create multiple children from the prototype child. |

## Properties :: [Widget](./Widget)
| Name            | Values | Description |
|-----------------|--------|-------------|
| visibleArea     | double   | Percent (0-100) of widget that is visible on screen              |
| visibleHeight   | double   | Percent (0-100) of the widget's height that is visible on screen |
| visibleWidth    | double   | Percent (0-100) of the widget's width that is visible on screen  |
| viewWidth       | double   | The width in screen pixels of the rendered widget  |
| viewheight      | double   | The height in screen pixels of the rendered widget  |
| viewx           | double   | The global x coordiate of the rendered widget  |
| viewy           | double   | The global y coordiate of the rendered widget  |

## Events :: [Widget](./Widget)
| Name            | Description |
|-----------------|-------------|
| onscreen(e)     | Fires the event sting "e" when the widget come on screen | 
| offscreen(e)    | Fires the event sting "e" when the widget goes off screen | 

## Methods :: [Widget](./Widget)
| Name            | Type   | Description |
|-----------------|--------|-------------|
|                 |        |             |

## Attributes :: [Widget](./Widget)
| Name    | Type   | Default | Description                                                                   |
|---------|--------|------------------|-------------------------------------------------------------------------------|


### Other Links You May Find Useful:
- [Event](./Event)
- [Eval](./Eval)
- [Decorated Widget](./DecoratedWidget)
