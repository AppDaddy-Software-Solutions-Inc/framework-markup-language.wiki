## Overview  <!-- omit in toc -->
The base class from which all widgets that can be used to collect data inside or outsode of a fork are derrived

## Attributes :: [VisibleWidget](./VisibleWidget) (inherited attributes)
| Name    | Type   | Req | Defaults to      | Description                                                                   |
|---------|--------|:---:|------------------|-------------------------------------------------------------------------------|
| visible       | bool      | true |                | Widget is visible or hidden                                           | |


## Events

| Name            | Description |
|-----------------|-------------|
| onscreen(e)     | Event string "e" to execute when the button appears on screen. See attributes `visibleArea`, `visibleHeight` and `visibleWidth`| |
| offscreen(e)    | Event string "e" to execute when the button moves off the screen. See attributes `visibleArea`, `visibleHeight` and `visibleWidth`| |

### Other Links You May Find Useful:
- [Event](./Event)
- [Eval](./Eval)
- [Decorated Widget](./DecoratedWidget)