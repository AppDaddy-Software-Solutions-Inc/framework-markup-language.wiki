## **&lt;GESTURE/>** : [**Widget**](./Widget)

The &lt;GESTURE/> widget creates a interactive gesture wrapper one or more child widgets. Mouse and touch gestures trigger the corresponding event. For simple **onclick** gestures, consider using [&lt;BUTTON/>](./Button) or [&lt;LINK/>](./Link). 

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| enabled | bool  | true  | Whether or not you can interact with the gesture. |
| cursor  | string | click |<li>alias → A cursor indicating that the current operation will create an alias of, or a shortcut of the item</li><li>allScroll → A cursor indicating scrolling in any direction</li><li>basic → The platform-dependent basic cursor</li><li>cell → A cursor indicating selectable table cells</li><li>click → A cursor that emphasizes an element being clickable, such as a hyperlink</li><li>contextMenu → A cursor indicating somewhere the user can trigger a context menu</li><li>copy → A cursor indicating that the current operation will copy the item</li><li>disappearing → A cursor indicating that the current operation will result in the disappearance of the item</li><li>forbidden → A cursor indicating an operation that will not be carried out</li><li>grab → A cursor indicating something that can be dragged</li><li>grabbing → A cursor indicating something that is being dragged</li><li>help → A cursor indicating help information</li><li>move → A cursor indicating moving something</li><li>noDrop → A cursor indicating somewhere that the current item may not be dropped</li><li>none → Hide the cursor</li><li>precise → A cursor indicating precise selection, such as selecting a pixel in a bitmap</li><li>progress → A cursor indicating the status that the program is busy but can still be interacted with</li><li>resizeColumn → A cursor indicating resizing a column, or an item horizontally</li><li>resizeDown → A cursor indicating resizing an object from its bottom edge</li><li>resizeDownLeft → A cursor indicating resizing an object from its bottom-left corner</li><li>resizeDownRight → A cursor indicating resizing an object from its bottom-right corner</li><li>resizeLeft → A cursor indicating resizing an object from its left edge</li><li>resizeLeftRight → A cursor indicating resizing an object bidirectionally from its left or right edge</li><li>resizeRight → A cursor indicating resizing an object from its right edge</li><li>resizeRow → A cursor indicating resizing a row, or an item vertically</li><li>resizeUp → A cursor indicating resizing an object from its top edge</li><li>resizeUpDown → A cursor indicating resizing an object bidirectionally from its top or bottom edge</li><li>resizeUpLeft → A cursor indicating resizing an object from its top-left corner</li><li>resizeUpLeftDownRight → A cursor indicating resizing an object bidirectionally from its top left or bottom right corner</li><li>resizeUpRight → A cursor indicating resizing an object from its top-right corner</li><li>resizeUpRightDownLeft → A cursor indicating resizing an object bidirectionally from its top right or bottom left corner</li><li>text → A cursor indicating selectable text</li><li>verticalText → A cursor indicating selectable vertical text</li><li>wait → A cursor indicating the status that the program is busy and therefore can not be interacted with</li><li>zoomIn → A cursor indicating zooming in</li><li>zoomOut → A cursor indicating zooming out</li> |
| onclick | string  |   | The event the gesture triggers on click/tap |
| onrightclick | string  |   | The event the gesture triggers on a right click |
| onlongpress | string  |   | The event the gesture triggers on a long press |
| ondoubletap | string  |   | The event the gesture triggers on a double click/tap |
| onswipeleft | string  |   | The event the gesture triggers when swiping left |
| onswiperight | string  |   | The event the gesture triggers when swiping right |
| onswipeup | string  |   | The event the gesture triggers when swiping up |
| onswipedown | string  |   | The event the gesture triggers when swiping down |
| onmouseover | string  |   | Trigers the event on mouse over |
| onmouseout | string  |   | Trigers the event on mouse out |

## Examples

###### Example #1 : a simple gesture

```xml
<FML>
    <CENTER>
        <GESTURE onswipeleft="toast('Swiped Left');" onswiperight="toast('Swiped Right');" onswipeup="toast('Swiped Up');" onswipedown="toast('Swiped Down');" >
            <BOX height="300" width="300" center="true" color="amber" layout="column">
                <ICON icon="swipe" size="190" />
                <TEXT size="64">
                    Swipe
                </TEXT>
            </BOX>
        </GESTURE>
    </CENTER>
</FML>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/gesture-example1.xml)

### Other Widget(s) You May Find Useful:
- [&lt;BUTTON/>](./Button)
- [&lt;LINK/>](./Link)