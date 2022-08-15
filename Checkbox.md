## Overview

The [`CHECKBOX`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Checkbox) widget creates a list of [`OPTION`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Option) widgets with one or more checkable boxes. The [`CHECKBOX`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Checkbox) returns its value as an array.


#### Table Of Contents

- [Overview](#overview)
    - [Table Of Contents](#table-of-contents)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
    - [Children:](#children)
- [Checkbox Attributes](#checkbox-attributes)
- [Examples](#examples)
  - [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
A [`CHECKBOX`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Checkbox) is for when a user input requires selecting a variable number of options.

#### Ideals:
- Present the question posed to the user above the `CHECKBOX` widget so it follows the standard Q&A order
- In most cases `CHECKBOX` `OPTION`s should be in a vertical column which is the default `layout`  

#### Restrictions:
- If a user is intended to select no more than a single option use a [`RADIO`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Radio) or [`SELECT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Select) widget.

#### Children:
`OPTION` which takes a `value` and a `label` see the [Example](#examples) for use.

## Checkbox Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id          | String     | null   | The id of the widget used for data binding. |
| visible   | Bool     | true   | Setting the widgets visibility. |
| mandatory      | Bool     | false   | Alerts a user when trying to submit a form without checking the widget. |
| editable       |  Bool | true   |  Sets whether or not the user can check the box. |
| enabled       | Bool  | true   | Greys out the widget, as well as setting editable to false|
| data        | String   | null   | The databroker id tied to the widgets data-bindings. See [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker). |
| value        | List   | []   | Hold the current options slected list of the checkbox, can not be preset  |
| width        | Int / %   | null   | The width of the widgets text field. |
| size        | Int   | null   | The size of the checkbox options icon. |
| color        | String   | null   | The color of the checkbox options icon |
| post       | Bool   | null   | Allows the field to be posted when visibility on the widget or its parent is false. If it is false it will never post the value. If left as null, it will post if visible. |
| onchange | String | n/a | declares events to be called on change | |
| layout | String | column | Orientation to layout the options, recommended not to use 'row' | |



## Examples

![Checkbox](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/checkbox.png)

```xml
<COL valign="center" halign="between">
    <CHECKBOX id="checkboxinput" size="30">
        <OPTION value="a" label="A"/>
        <OPTION value="b" label="B"/>
        <OPTION value="c" label="C"/>
        <OPTION value="d" label="D"/>
    </CHECKBOX>
    <TEXT value="Checkbox: {checkboxinput}" />
</COL>
```

---

### Other Widgets You May Find Useful:
- [Radio](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Radio)
- [Select](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Select)
- [Form](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Form)
- [Databroker](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker)
