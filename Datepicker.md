## Overview

The [`DATEPICKER`](./Datepicker) widget is a specialized type of [`INPUT`](./Input) that opens a calendar style datepicker, and displays the date in an input field. Datepicker uses [`DateFormat`](https://api.flutter.dev/flutter/intl/DateFormat-class.html) class notation from Flutter.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Functional Attributes](#functional-attributes)
- [Style Attributes](#style-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
				- [(*img. b*)](#img-b)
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

## Functional Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id   | string   | null   | The id of the widget used for databinding. |
| value | string | null |  The value passed into the field. |
| default | string | null |   The value if `Value` is null.  |
| type | string | 'date'  | Whether or not the widget will post to a postbroker. 'True' will always post even when visible="false", 'false' will never post. |
| mode | string | 'gui' | The display format of the datepicker popup. Can be `gui`, `input`, or (to choose the start display with the user option to switch) `bothgui`, `bothinput`.  |
| format  | string | 'y/M/d' 'H:m' 'y/M/d H:m' | The expected format of the input and output of the widget. Will default if not specified or if `yMd`. Uses Flutters [`DateFormat`](https://api.flutter.dev/flutter/intl/DateFormat-class.html) class.  |
| newest | string | ''  | The newest date available when picking from the calendar. |
| oldest | string | ''  | The oldest date available when pikcing from the calendar. |


##FormField Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| post | bool   | Post when visible. | Whether or not the widget will post to a postbroker. 'true' will always post even when visible="false", 'false' will never post. |
| mandatory | bool  | false | Pops an alarm if the field is blank when `complete()` is called when in a form. ||
| editable  | bool  | true |   If the field is editable. Allows for highlighting of text and focus of the field.  ||
| enabled  | bool  | true |   If the field is editable and has styling to denote disabled, as well as blocks focus. ||
| alarming  | bool   | false |   If the field has an alarm that is being triggered.  ||
| error | bool   | false   |   Set to true to display error border and text.  ||
| errortext | string | '' |   The error text displayed below the widget when `error` is true.  ||
| hint | string | '' |   The hint text displayed within the widget when the value is blank.  ||

## Style Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| width | int | 200/width of parent | width of the input field | |
| size | int | 16 | Input font size | |
| bordercolor | List Colors | Theme | The bordercolor, ="enabled, disabled, focus, error" | |
| border | string | outline | The type of border "outline", "underline", "none". | |
| radius | int | 2 | The radius of the border, used with `outline`. | |
| borderwidth | int | 1 | The width of the border if set. | |

## Examples

###### (*fig. a*)
A [`DATEPICKER`] that is opened.   
```xml
<FML>
	<CENTER>
		<DATEPICKER id="dt1" clear="true" type="datetime"/>
		<TEXT value="{dt1}"/>
		<BUTTON onclick="fire('dt1')" label="Open Picker" />
	</CENTER>        
</FML>
```

###### (*img. a*)
![Datepicker Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/DATEPICKER-figa.png)

###### (*img. b*)
![Timepicker Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/DATEPICKER-figb.png)


![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/datepicker-example1.xml?title=Datepicker&nbsp;Example1)

## Other Widgets You May Find Useful:
- [Datasources](./Datasources)

