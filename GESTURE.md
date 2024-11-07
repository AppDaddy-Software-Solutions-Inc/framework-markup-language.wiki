## **&lt;GESTURE/>** : [**Widget**](./Widget)

The &lt;GESTURE/> widget creates a interactive gesture wrapper one or more child widgets. Mouse and touch gestures trigger the corresponding event. For simple **onclick** gestures, consider using [&lt;BUTTON/>](./Button) or [&lt;LINK/>](./Link). 

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| enabled | bool  | true  | Whether or not you can interact with the gesture. |
| cursor  | string | click | <li>alias</li> : A cursor indicating that the current operation will create an alias of, or a shortcut of the item.<li>allScroll</li> : A cursor indicating scrolling in any direction.<li>basic</li> : The platform-dependent basic cursor.<li>cell</li> : A cursor indicating selectable table cells.<li>click</li> : A cursor that emphasizes an element being clickable, such as a hyperlink.<li>contextMenu</li> : A cursor indicating somewhere the user can trigger a context menu.<li>copy</li> : A cursor indicating that the current operation will copy the item.<li>disappearing</li> : A cursor indicating that the current operation will result in the disappearance of the item.<li>forbidden</li> : A cursor indicating an operation that will not be carried out.<li>grab</li> : A cursor indicating something that can be dragged.<li>grabbing</li> : A cursor indicating something that is being dragged.<li>help</li> : A cursor indicating help information.<li>move</li> : A cursor indicating moving something.<li>noDrop</li> : A cursor indicating somewhere that the current item may not be dropped.<li>none</li> : Hide the cursor.<li>precise</li> : A cursor indicating precise selection, such as selecting a pixel in a bitmap.<li>progress</li> : A cursor indicating the status that the program is busy but can still be interacted with.<li>resizeColumn</li> : A cursor indicating resizing a column, or an item horizontally.<li>resizeDown</li> : A cursor indicating resizing an object from its bottom edge.<li>resizeDownLeft</li> : A cursor indicating resizing an object from its bottom-left corner.<li>resizeDownRight</li> : A cursor indicating resizing an object from its bottom-right corner.<li>resizeLeft</li> : A cursor indicating resizing an object from its left edge.<li>resizeLeftRight</li> : A cursor indicating resizing an object bidirectionally from its left or right edge.<li>resizeRight</li> : A cursor indicating resizing an object from its right edge.<li>resizeRow</li> : A cursor indicating resizing a row, or an item vertically.<li>resizeUp</li> : A cursor indicating resizing an object from its top edge.<li>resizeUpDown</li> : A cursor indicating resizing an object bidirectionally from its top or bottom edge.<li>resizeUpLeft</li> : A cursor indicating resizing an object from its top-left corner.<li>resizeUpLeftDownRight</li> : A cursor indicating resizing an object bidirectionally from its top left or bottom right corner.<li>resizeUpRight</li> : A cursor indicating resizing an object from its top-right corner.<li>resizeUpRightDownLeft</li> : A cursor indicating resizing an object bidirectionally from its top right or bottom left corner.<li>text</li> : A cursor indicating selectable text.<li>verticalText</li> : A cursor indicating selectable vertical text.<li>wait</li> : A cursor indicating the status that the program is busy and therefore can not be interacted with.<li>zoomIn</li> : A cursor indicating zooming in.<li>zoomOut</li> : A cursor indicating zooming out. |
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