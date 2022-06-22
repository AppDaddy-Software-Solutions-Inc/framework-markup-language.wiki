## Overview

The [`RADIO`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) widget creates a list of [`OPTION`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) widgets with an interactive radio selector. Only one [`OPTION`] can be selected at a time per [`RADIO`].

<br/>



#### Table Of Contents

- [Attributes](#attributes)
- [Usage](#Usage)
  - [Ideals](#ideals)
  - [Restrictions](#restrictions)
- [Examples](#examples) 
  - [fig. a](#figa) 
  - [img. a](#imga) 

<br/>


## Usage
A [`RADIO`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) can be used when a user is required to select one of multiple values.

#### Ideals:
- Tied to a [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) to provide a list of options when multiple items are needed.


#### Restrictions:
- For more complex selections, consider using the [`SELECT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) widget.
- A user can only select one [`OPTION`] per [`RADIO`] at a time.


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
| databroker        | String   | null   | The databroker id tied to the widgets data-bindings. See [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget). |
| value        | String   | null   | The initial value that the widget will mark as selected, can be a list separated by commas. |
| defaultvalue        | String   | null   | The default value of the widget if selection of a value is null or empty. |
| width        | Int / %   | null   | The width of the widget. |
| size        | Int   | null   | The size of the [`RADIO`] icon. |
| color        | String   | null   | The color of the checkbox icon |
| post       | Bool   | null   | Allows the field to be posted when visibility on the widget or its parent is false. If it is false it will never post the value. If left as null, it will post if visible. |
| onchange | String | n/a | declares events to be called on change | |

<br/>
<br/>


## Examples
<br/>

[`RADIO`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) with a value of yes selected on startup.

```xml
<TEMPLATE>
    <CARD width="600" height="300" elevation="10" color="blue">
        <RADIO size="50" width="80" value="yes">
            <OPTION value="yes" label="yes"/>
            <OPTION value="no" label="no"/>
        </RADIO>
    </CARD>
</TEMPLATE>
```
###### (*fig. a*)
 


![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/RADIO-figa.png)
###### (*img. a*)



<br/>
<br/>
<br/>



### Other Widgets You May Find Useful:
- [Locations Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget)
- [Databroker Widget]()
- [Framework Widgets](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Framework-Wrapped-Widgets)
<br/>
<br/>
<br/>