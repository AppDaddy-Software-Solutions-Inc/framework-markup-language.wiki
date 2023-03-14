## Overview  <!-- omit in toc -->
The base class from which all widgets that can be used to collect data inside or outside of a form are derrived.

## Attributes :: [VisibleWidget](./VisibleWidget) (inherited attributes)
| Name    | Type   | Req | Defaults to      | Description                                                                   |
|---------|--------|:---:|------------------|-------------------------------------------------------------------------------|
| visible | bool   | true |                 | Widget is visible or hidden. Hidden fields that are part of a form are not posted unless the `post` attribute is true                                                   | |


## Events

| Name            | Description |
|-----------------|-------------|
| onscreen(e)     | Event string "e" to execute when the button appears on screen. See attributes `visibleArea`, `visibleHeight` and `visibleWidth`| |
| offscreen(e)    | Event string "e" to execute when the button moves off the screen. See attributes `visibleArea`, `visibleHeight` and `visibleWidth`| |

### Other Links You May Find Useful:
- [Event](./Event)
- [Eval](./Eval)
- [Decorated Widget](./DecoratedWidget)