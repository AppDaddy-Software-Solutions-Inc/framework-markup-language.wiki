## **&lt;GESTURE/>** : [**Widget**](./Widget)

The &lt;GESTURE/> widget creates a interactive gesture wrapper one or more child widgets. Mouse and touch gestures trigger the corresponding event. For simple **onclick** gestures, consider using [&lt;BUTTON/>](./Button) or [&lt;LINK/>](./Link). 

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| enabled | bool  | true  | Whether or not you can interact with the gesture. |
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