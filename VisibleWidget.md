## Overview  <!-- omit in toc -->
The Visible Widget base class from which all widgets that display on screen inherit from.

## Attributes :: [BaseWidget](./BaseWidget) (inherited attributes)
| Name    | Type   | Req | Defaults to      | Description                                                                   |
|---------|--------|:---:|------------------|-------------------------------------------------------------------------------|
| visible       | bool      | true |                | Widget is visible or hidden                                           | |
| visibleArea   | double    |      |                | Percent (0-100) of widget that is visible on screen                        |
| visibleHeight | double    |      |                | Percent (0-100) of the widget's height that is visible on screen          |
| visibleWidth  | double    |      |                | Percent (0-100) of the widget's width that is visible on screen            |

## Events

| Name            | Description |
|-----------------|-------------|
| onscreen(e)     | Event string "e" to execute when the widget appears on screen. See attributes `visibleArea`, `visibleHeight` and `visibleWidth` above| |
| offscreen(e)    | Event string "e" to execute when the widget moves off the screen. See attributes `visibleArea`, `visibleHeight` and `visibleWidth` above | |

### Other Links You May Find Useful:
- [Event](./Event)
- [Eval](./Eval)
- [Decorated Widget](./DecoratedWidget)
