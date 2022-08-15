## Overview

The [`RADIO`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) widget creates a list of [`OPTION`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) widgets with an interactive radio selector. Only one radio `OPTION` can be selected for the `RADIO`.

<br/>



#### Table Of Contents

- [Overview](#overview)
    - [Table Of Contents](#table-of-contents)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Examples](#examples)
  - [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
A [`RADIO`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) is for when a user input requires a single choice from a number of options.

#### Ideals:
- Present the question posed to the user above the `RADIO` widget so it follows the standard Q&A order
- In most cases `RADIO` `OPTION`s should be in a vertical column which is the default `layout`  


#### Restrictions:
- For more complex selections, consider using the [`SELECT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) widget.
- A user can only select one [`OPTION`] within the [`RADIO`] at a time.


<br/>
<br/>


##Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id          | String     | null   | The id of the widget used for data binding. |
| visible   | Bool     | true   | Setting the widgets visibility. |
| mandatory      | Bool     | false   | Alerts a user when trying to submit a form without checking the widget. |
| editable       |  Bool | true   |  Sets whether or not the user can check the box. |
| enabled       | Bool  | true   | Greys out the widget, as well as setting editable to false|
| data        | String   | null   | The databroker id tied to the widgets data-bindings. See [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget). |
| value        | String | null | The initial value that the widget will mark as selected, can be a list separated by commas. |
| width        | Int / %   | null   | The width of the widget. |
| size        | Int   | null   | The size of the [`RADIO`] icon. |
| color        | String   | null   | The color of the checkbox icon |
| post       | Bool   | null   | Allows the field to be posted when visibility on the widget or its parent is false. If it is false it will never post the value. If left as null, it will post if visible. |
| onchange | String | n/a | declares events to be called on change | |
| layout | String | column | Orientation to layout the options, recommended not to use 'row' | |


## Examples

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/RADIO-figa.png)
```xml
<RADIO id="radio" size="30" value="#0000FF" layout="column">
    <OPTION value="#FF0000" label="Red"/>
    <OPTION value="#0000FF" label="Blue"/>
    <OPTION value="#00FF00" label="Green"/>
    <OPTION value="#000000" label="Black"/>
</RADIO>
```

---

### Other Widgets You May Find Useful:
- [Checkbox](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Checkbox)
- [Select](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Select)
- [Form](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Form)
- [Databroker](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker)