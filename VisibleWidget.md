## Overview  <!-- omit in toc -->
Visible widgets inherit from [Base Widget]. A visible widget is any widget that draws on the screen for a user to interact with such as a button, row, column, table, and more. Some visible widgets, specifically those used to layout, have one more level of inheritance called a LayoutWidget. 

All visible widgets have specific attributes that can be bound to and set:

## Attributes :: [BaseWidget](./BaseWidget)
| Name    | Type   | Defaults | Description                                                                   |
|---------|--------|------------------|-------------------------------------------------------------------------------|
| visible       | bool      | true |    Widget is visible or hidden                                           |
| onscreen(e)  | event |    | Event string "e" to execute when the widget appears on screen. See attributes `visibleArea`, `visibleHeight` and `visibleWidth` |
| offscreen(e)   | event | | Event string "e" to execute when the widget moves off the screen. See attributes `visibleArea`, `visibleHeight` and `visibleWidth` |
| visibleArea   | double    |      |                | Percent (0-100) of widget that is visible on screen                        |
| visibleHeight | double    |      |                | Percent (0-100) of the widget's height that is visible on screen          |
| visibleWidth  | double    |      |                | Percent (0-100) of the widget's width that is visible on screen            |
| pad | double    |  double  |                | The space on the inside of a widget, padding its children, can be comma seperated. Values are: "All",  "Top, Right, Bottom, " or "Vertical, Horizontal".|
| margin | double    |  double    |                | The space on the outside of a widget, can be comma seperated. Values are: "All",  "Top, Right, Bottom, " or "Vertical, Horizontal".   |


All visible widgets also take certain children that can enhance the function of that widget, such as animations or tooltips. 

## Properties
| Name    | Type   | Description                                                                   |
|---------|--------|-------------------------------------------------------------------------------|
| parent | string | The id of the widgets parent. 
| child | string | The id of the widgets child. 



### Other Links You May Find Useful:
- [Event](./Event)
- [Eval](./Eval)
- [Decorated Widget](./DecoratedWidget)
