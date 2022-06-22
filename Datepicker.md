## Overview

The [`DATEPICKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget is a specialized type of [`INPUT`] that opens a calendar style datepicker, and displays the date in an input field.

<br/>



#### Table Of Contents

- [Overview](#overview)
		- [Table Of Contents](#table-of-contents)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Datepicker Attributes](#datepicker-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
-To allow a user to pick a date using the calendar.

#### Ideals:
-When a date input is needed with a more user friendly UI.

#### Restrictions:
-The DATEPICKER will only take yyyy-MM-dd format by default.


<br/>
<br/>


## Datepicker Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id   | String   | null   | The id of the widget used for databinding. |
| Post | Bool   | Post When Visible   | Whether or not the widget will post to a postbroker. 'True' will always post even when visible="false", 'false' will never post. |
| Mandatory | bool  | 'false'  | Pops an alarm if the field is blank when `complete()` is called. |
| Editable  | bool  | 'true' |   Whether or not the clear button appears and you can edit the input field.  |
| Enabled  | bool  | 'true' |   The ability to open the calendar. |
| Alarming  | bool   | 0   |   The opacity of the widget from 0.0-1.0.  |
| Value | String | null |  The value passed into the field. |
| Default | String | null |   The value if `Value` is null.  |
| Format  | String | 'yyyy-MM-dd' | The expected format of the input and output of the widget.  |
| Width  | Int  | 100 |  The width of the input field.  |

<br/>
<br/>


## Examples
<br/>

```xml
<TEMPLATE>
    <CARD width="300" height="100">
        <DATEPICKER value="{dates}"/>
    </CARD>
</TEMPLATE>
```
###### (*fig. a*)
A [`DATEPICKER`] that is opened.   

<br/>
<br/>

![Datepicker Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/DATEPICKER-figa.png)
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