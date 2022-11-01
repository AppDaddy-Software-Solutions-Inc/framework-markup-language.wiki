## Overview

The [`DATEPICKER`](./Datepicker) widget is a specialized type of [`INPUT`](./Input) that opens a calendar style datepicker, and displays the date in an input field.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Datepicker Attributes](#datepicker-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
-To allow a user to pick a date using the calendar and clock UI elements.

#### Ideals:
-When a date input is needed with a more user friendly UI than a formatted [`INPUT`](./Input).

#### Restrictions:
- The [`DATEPICKER`](./Datepicker) will be yyyy-MM-dd format by default. 
- The format can be changed with the `format` attribute.
- The input and output formats will always be the same. If required to be different, using [`evals`](./eval) such as `todate()` and other methods of data manipulation is required.

## Datepicker Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id   | string   | null   | The id of the widget used for databinding. |
| Post | bool   | Post When Visible   | Whether or not the widget will post to a postbroker. 'True' will always post even when visible="false", 'false' will never post. |
| Mandatory | bool  | 'false'  | Pops an alarm if the field is blank when `complete()` is called. |
| Editable  | bool  | 'true' |   Whether or not the clear button appears and you can edit the input field.  |
| Enabled  | bool  | 'true' |   The ability to open the calendar. |
| Alarming  | bool   | 0   |   The opacity of the widget from 0.0-1.0.  |
| Value | string | null |  The value passed into the field. |
| Default | string | null |   The value if `Value` is null.  |
| Format  | string | 'yyyy-MM-dd' | The expected format of the input and output of the widget.  |
| Width  | int  | 100 |  The width of the input field.  |

## Examples

```xml
<TEMPLATE>
    <CARD width="300" height="100">
        <DATEPICKER value="{dates}"/>
    </CARD>
</TEMPLATE>
```
###### (*fig. a*)
A [`DATEPICKER`] that is opened.   

![Datepicker Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/DATEPICKER-figa.png)
###### (*img. a*)

## Other Widgets You May Find Useful:
- [Datasources](./Datasources)

