## Overview  <!-- omit in toc -->
The Visible Widget base class from which all widgets that display on screen inherit from.

## Attributes

| Name    | Type   | Req | Defaults to      | Description                                                                   |
|---------|--------|:---:|------------------|-------------------------------------------------------------------------------|
| visibleArea | int    |     |                 | Percent (0-100) of widget that is visible on screen                        |
| visibleHeight | int    |     |                | Percent (0-100) of the widget's height that is visible on screen          |
| visibleWidth | int    |     |                | Percent (0-100) of the widget's width that is visible on screen            |

## Events

| Name            | Type   | Description |
|-----------------|--------|-------------|
| onscreen(e)     |        | Event string "e" to execute when the button appears on screen. See attributes `visibleArea`, `visibleHeight` and `visibleWidth`| |
| offscreen(e)    |        | Event string "e" to execute when the button moves off the screen. See attributes `visibleArea`, `visibleHeight` and `visibleWidth`| |

### Other Links You May Find Useful:
- [Event](./Event)
- [Eval](./Eval)
- [Decorated Widget](./DecoratedWidget)
