## Viewable :: [Constrained](./Constrained)

## Overview
This is an inherited widget and cannot be instantiated directly using markup.

## Attributes :: [Constrained](./Constrained)
| Name    | Type   | Default | Description                                                                   |
|---------|--------|------------------|-------------------------------------------------------------------------------|
| visible       | bool      | true |    Widget is visible or hidden                                           |
| pad | double    |  double  |              The space on the inside of a widget, padding its children, can be comma seperated. Values are: "All",  "Top, Right, Bottom, " or "Vertical, Horizontal".|
| margin | double    |  double    |           The space on the outside of a widget, can be comma seperated. Values are: "All",  "Top, Right, Bottom, " or "Vertical, Horizontal".   |
| visibleArea   | double    |        Percent (0-100) of widget that is visible on screen                        |
| visibleHeight | double    |             Percent (0-100) of the widget's height that is visible on screen          |
| visibleWidth  | double    |          Percent (0-100) of the widget's width that is visible on screen            |
| width           | int / %    | | The width of the widget. |
| height          | int / %    | | The height of the widget. |
| maxwidth           | int / %   | Infinity | The maximum width of the widget. Used when width/height is a % or null.|
| maxheight          | int / %  |  Infinity | The maximum height of the widget. Used when width/height is a % or null. |
| minwidth           | int / %   | 0 | The minimum width of the widget. Used when width/height is a % or null. |
| minheight          | int / %   | 0 | The minimum height of the widget. Used when width/height is a % or null. |
| data | id   |  | The datasource id used to create multiple children from the prototype child. |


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
