## **&lt;GESTURE/>** : [**ViewableWidget**](./ViewableWidget)

The &lt;GESTURE/> widget creates a interactable wrapper around a widget, allowing a widget to listen for gestures and call an event when a specified gesture occurs

#### Restrictions:
- Consider widgets such as [`<BUTTON/>`] if simple tap and click interactions are needed. 

## Attributes :: [BaseWidget](./BaseWidget) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| enabled | bool  | 'true'  | Whether or not you can interact with the gesture. |
| onclick | string  | null  | The event the gesture triggers on click/tap |
| onrightclick | string  | null  | The event the gesture triggers on a right click |
| onlongpress | string  | null  | The event the gesture triggers on a long press |
| ondoubletap | string  | null  | The event the gesture triggers on a double click/tap |
| onswipeleft | string  | null  | The event the gesture triggers when swiping left |
| onswiperight | string  | null  | The event the gesture triggers when swiping right |
| onswipeup | string  | null  | The event the gesture triggers when swiping up |
| onswipedown | string  | null  | The event the gesture triggers when swiping down |

## Examples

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
- [BUTTON](./Button)
- [LINK](./Link)