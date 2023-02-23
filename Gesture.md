## Overview

The [`GESTURE`](./Gesture) widget creates a interactable wrapper around a widget. 

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
  - [Other Widget(s) You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
- To allow a widget to listen for gestures and call an event when a specified gesture occurs

#### Ideals:
- Before using a link ensure a `<BUTTON>` would not suffice for your use-case for uniformity.

#### Restrictions:
- You may only choose one of the following attributes within a `<LINK>` widget: `url` / `onclick` / `ondoubletap` / `onlongpress` 

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id    | string   | null     | The id of the widget used for databinding. |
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

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/gesture-example1.xml&amp;title=Gesture&nbsp;Example1)

### Other Widget(s) You May Find Useful:
- [BUTTON](./Button)
- [LINK](./Link)