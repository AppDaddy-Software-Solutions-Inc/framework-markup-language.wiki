## Overview

The [`DATEPICKER`](./Datepicker) widget is a specialized type of [`INPUT`](./Input) that opens a calendar style datepicker, and displays the date in an input field. Datepicker uses [`DateFormat`](https://api.flutter.dev/flutter/intl/DateFormat-class.html) class notation from Flutter.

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
-To allow a user to pick a date or time using the calendar and clock UI elements.

#### Ideals:
-When a date input is needed with a more user friendly UI than a formatted [`INPUT`](./Input).

#### Restrictions:
- The [`DATEPICKER`](./Datepicker) will be yMd format by default. 
- The format can be changed with the `format` attribute.
- The format is independent of the type, a `type` of `datetime` will still output the `format` if it is set.
- The input and output formats will always be the same. If required to be different, using [`evals`](./eval) such as `todate()` and other methods of data manipulation is required.

## Datepicker Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id   | string   | null   | The id of the widget used for databinding. |
| post | bool   | Post When Visible   | Whether or not the widget will post to a postbroker. 'True' will always post even when visible="false", 'false' will never post. |
| mandatory | bool  | 'false'  | Pops an alarm if the field is blank when `complete()` is called. |
| editable  | bool  | 'true' |   Whether or not the clear button appears and you can edit the input field.  |
| enabled  | bool  | 'true' |   The ability to open the calendar. |
| alarming  | bool   | 0   |   The opacity of the widget from 0.0-1.0.  |
| value | string | null |  The value passed into the field. |
| default | string | null |   The value if `Value` is null.  |
| type | bool   | Post When Visible   | Whether or not the widget will post to a postbroker. 'True' will always post even when visible="false", 'false' will never post. |
| mode | bool   | Post When Visible   | Whether or not the widget will post to a postbroker. 'True' will always post even when visible="false", 'false' will never post. |
| format  | string | 'y/M/d' 'H:m' 'y/M/d H:m' | The expected format of the input and output of the widget. Will default if not specified or if `yMd`. Uses Flutters [`DateFormat`](https://api.flutter.dev/flutter/intl/DateFormat-class.html) class.  |
| width  | int  | 100 |  The width of the input field.  |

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

