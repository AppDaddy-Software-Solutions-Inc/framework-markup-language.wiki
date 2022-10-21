## Overview

The [`RADIO`](./Radio) widget creates a list of [`OPTION`](./Option) widgets with an interactive radio selector. Only one radio `OPTION` can be selected for the `RADIO`.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Examples](#examples)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
A [`RADIO`](./Radio) is for when a user input requires a single choice from a number of options.

#### Ideals:
- Present the question posed to the user above the `RADIO` widget so it follows the standard Q&A order
- In most cases `RADIO` `OPTION`s should be in a vertical column which is the default `layout`  

#### Restrictions:
- For more complex selections, consider using the [`SELECT`](./Select) widget.
- A user can only select one [`OPTION`] within the [`RADIO`] at a time.

##Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id          | string     | null   | The id of the widget used for data binding. |
| visible   | bool     | true   | Setting the widgets visibility. |
| mandatory      | bool     | false   | Alerts a user when trying to submit a form without checking the widget. |
| editable       |  Bool | true   |  Sets whether or not the user can check the box. |
| enabled       | bool  | true   | Greys out the widget, as well as setting editable to false|
| data        | string   | null   | The databroker id tied to the widgets data-bindings. See [Databrokers](./Databrokers). |
| value        | string | null | The initial value that the widget will mark as selected, can be a list separated by commas. |
| width        | int / %   | null   | The width of the widget. |
| size        | int   | null   | The size of the [`RADIO`] icon. |
| color        | string   | null   | The color of the checkbox icon |
| post       | bool   | null   | Allows the field to be posted when visibility on the widget or its parent is false. If it is false it will never post the value. If left as null, it will post if visible. |
| onchange | string | n/a | declares events to be called on change | |
| layout | string | column | Orientation to layout the options, recommended not to use 'row' | |

## Examples

![Radio](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/radio.png)
```xml
<RADIO id="radio" size="30" value="#0000FF" layout="column">
    <OPTION value="#FF0000" label="Red"/>
    <OPTION value="#0000FF" label="Blue"/>
    <OPTION value="#00FF00" label="Green"/>
    <OPTION value="#000000" label="Black"/>
</RADIO>
```

---

## Other Widgets You May Find Useful:
- [Checkbox](./Checkbox)
- [Select](./Select)
- [Form](./Form)
- [Databrokers](./Databrokers)