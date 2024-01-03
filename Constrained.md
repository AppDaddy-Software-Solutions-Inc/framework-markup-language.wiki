## Constrained :: [Widget](./Widget)

## Overview  <!-- omit in toc -->
Visible widgets inherit from [Base Widget]. A visible widget is any widget that draws on the screen for a user to interact with such as a button, row, column, table, and more. Some visible widgets, specifically those used to layout, have one more level of inheritance called a LayoutWidget. 

All visible widgets have specific attributes that can be bound to and set:

## Attributes :: [Constrained](./Constrained)
| Name            | Type   | Default  | Description | Req      |
|-----------------|--------|----------|-------------|----------|
| width           | int / %    | | The width of the widget expressed in pixels or as a percentage of its parent. |
| height          | int / %    | | The height of the widget expressed in pixels size or as a percentage of its parent. |
| maxwidth        | int / %    | Infinity | The maximum width of the widget. Used when width/height is a % or null.|
| maxheight       | int / %    | Infinity | The maximum height of the widget. Used when width/height is a % or null. |
| minwidth        | int / %    | 0 | The minimum width of the widget. Used when width/height is a % or null. |
| minheight       | int / %    | 0 | The minimum height of the widget. Used when width/height is a % or null. |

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



## Attributes :: [Widget](./Widget)
| Name    | Type   | Default | Description                                                                   |
|---------|--------|------------------|-------------------------------------------------------------------------------|
| visible       | bool      | true |    Widget is visible or hidden                                           |
| onscreen(e)  | event |    | Event string "e" to execute when the widget appears on screen. See attributes `visibleArea`, `visibleHeight` and `visibleWidth` |
| offscreen(e)   | event | | Event string "e" to execute when the widget moves off the screen. See attributes `visibleArea`, `visibleHeight` and `visibleWidth` |
| pad | double    |  double  |              The space on the inside of a widget, padding its children, can be comma seperated. Values are: "All",  "Top, Right, Bottom, " or "Vertical, Horizontal".|
| margin | double    |  double    |           The space on the outside of a widget, can be comma seperated. Values are: "All",  "Top, Right, Bottom, " or "Vertical, Horizontal".   |

## Properties :: [BaseWidget](./BaseWidget)
| Name    | Type   | Description                                                                   |
|---------|--------|-------------------------------------------------------------------------------|
| visibleArea   | double    |        Percent (0-100) of widget that is visible on screen                        |
| visibleHeight | double    |             Percent (0-100) of the widget's height that is visible on screen          |
| visibleWidth  | double    |          Percent (0-100) of the widget's width that is visible on screen            |


All visible widgets also take certain children that can enhance the function of that widget, such as animations or tooltips. 



### Other Links You May Find Useful:
- [Event](./Event)
- [Eval](./Eval)
- [Decorated Widget](./DecoratedWidget)
