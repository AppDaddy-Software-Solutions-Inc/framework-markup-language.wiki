## Overview

The [`SCROLLER`](./Scroller) widget creates a directional scrollable area for its children.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
- If children widget(s) potentially wont fit within the parent add a scroller around the children to ensure no overflows or shrinking.

#### Ideals:
- When a child with larger footprint needs to be fit within a smaller area specified by the parent.
- When a parent could shrink due to screen size/layout but you don't want to impose that constraint on the child.

#### Restrictions:
- Avoid nesting too many scrollers or the UX will be frustrating.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id   | String   | null   | The ID of the widget used for databinding.  | . |
| layout | String   | column | Direction to be scrollable + children laid out, can be `column`, `col` or `row`.  | . |
| scrollbar | Bool  | null  | Shows a scrollbar over the scroller. If true, it will show all the time, if null, it will show only when scrolling and if false its hidden | |
| onscrolltoend             | String | null | Triggers an event the first time a user scrolls to the bottom, useful for Terms and Conditions |
| center             | Bool |  false | The widgets children will be centered. `halign` and `valign` override this in their respective directions. |
| halign             | String | start | The horizontal alignment of the children. In all cases this can be 'start', 'top', 'end', 'bottom', 'center'. |
| valign             | String | start | The vertical alignment of the children. In all cases this can be 'start', 'top', 'end', 'bottom', 'center'. |

## Examples

```xml
<T>
    <BOX width="500" height="500">
        <SCROLL>
            <BOX width="500" height="200" color="random" />
            <BOX width="500" height="200" color="random" />
            <BOX width="500" height="200" color="random" />
            <BOX width="500" height="200" color="random" />
            <BOX width="500" height="200" color="random" />
        </SCROLL>
    </BOX>
</T>
```

## Other Widgets You May Find Useful:
- [`BOX`](./Box)

