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

All visible widgets also take certain children that can enhance the function of that widget, such as animations or tooltips. 

## Children

| Name            | Description |
|-----------------|-------------|


### Other Links You May Find Useful:
- [Event](./Event)
- [Eval](./Eval)
- [Decorated Widget](./DecoratedWidget)
