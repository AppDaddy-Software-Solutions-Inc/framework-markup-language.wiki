## **&lt;SCROLLER/>** : [**&lt;BOX/>**](./Box)

The &lt;SCROLLER/> or &lt;SCROLL/> widget creates a directional scrollable area for its children.

#### Restrictions:
- Avoid nesting too many scrollers or the UX will be frustrating.

## Attributes :: [VisibleWidget](./VisibleWidget) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| layout | string   | column | Direction to be scrollable + children laid out, can be `column`, `col` or `row`.  | . |
| scrollbar | bool  | null  | Shows a scrollbar over the scroller. If true, it will show all the time, if null, it will show only when scrolling and if false its hidden | |
| onscrolltoend             | string | null | Triggers an event the first time a user scrolls to the bottom, useful for Terms and Conditions |
| center             | bool |  false | The widgets children will be centered. `halign` and `valign` override this in their respective directions. |
| halign             | string | start | The horizontal alignment of the children. In all cases this can be 'start', 'top', 'end', 'bottom', 'center'. |
| valign             | string | start | The vertical alignment of the children. In all cases this can be 'start', 'top', 'end', 'bottom', 'center'. |

## Examples

```xml
<FML>
    <BOX width="500" height="500">
        <SCROLL>
            <BOX width="500" height="200" color="random" />
            <BOX width="500" height="200" color="random" />
            <BOX width="500" height="200" color="random" />
            <BOX width="500" height="200" color="random" />
            <BOX width="500" height="200" color="random" />
        </SCROLL>
    </BOX>
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/scroller-example1.xml)

## Other Widgets You May Find Useful:
- [&lt;BOX/>](./Box)

