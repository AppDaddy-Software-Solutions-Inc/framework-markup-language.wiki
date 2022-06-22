## Overview

The [`CHECKBOX`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Checkbox) widget creates a list of [`OPTION`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Option) widgets with an interactive checkbox. The [`CHECKBOX`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Checkbox) can return multiple values in an array.

<br/>



#### Table Of Contents

- [Overview](#overview)
    - [Table Of Contents](#table-of-contents)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Container Attributes](#container-attributes)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
  - [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
A [`CHECKBOX`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Checkbox) can be used when multiple user inputs are needed, or for simple binary selections.

#### Ideals:
- Tied to a [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker) to provide a list of options when multiple selections are needed.
- To display user preferences with some selected beforehand.

#### Restrictions:
- For more complex selections, consider using the [`SELECT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Select) widget.


<br/>
<br/>


## Container Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id          | String     | null   | The id of the widget used for data binding. |
| visible   | Bool     | true   | Setting the widgets visibility. |
| mandatory      | Bool     | false   | Alerts a user when trying to submit a form without checking the widget. |
| editable       |  Bool | true   |  Sets whether or not the user can check the box. |
| enabled       | Bool  | true   | Greys out the widget, as well as setting editable to false|
| data        | String   | null   | The databroker id tied to the widgets data-bindings. See [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget). |
| value        | String   | null   | The initial value that the widget will mark as selected, can be a list separated by commas. |
| defaultvalue        | String   | null   | The default value of the widget if selection of a value is null or empty. |
| width        | Int / %   | null   | The width of the widgets text field. |
| size        | Int   | null   | The size of the checkbox icon. |
| color        | String   | null   | The color of the checkbox icon |
| post       | Bool   | null   | Allows the field to be posted when visibility on the widget or its parent is false. If it is false it will never post the value. If left as null, it will post if visible. |
| onchange | String | n/a | declares events to be called on change | |

<br/>
<br/>


## Examples
<br/>

[`CHECKBOX`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Checkbox) with a value of yes selected on startup.

```xml
<TEMPLATE>
    <CARD width="600" height="300" elevation="10" color="blue">
        <CHECKBOX color="red" size="50" width="80" value="yes">
            <OPTION value="yes" label="yes"/>
            <OPTION value="no" label="no"/>
        </CHECKBOX>
    </CARD>
</TEMPLATE>
```
###### (*fig. a*)
 


![Checkbox Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CHECKBOX-figa.png)
###### (*img. a*)


<br/>
<br/>
<br/>



### Other Widgets You May Find Useful:
- [Input](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Input)
- [Databroker](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker)
- [Form](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Form)
<br/>
<br/>
<br/>