## DATEPICKER : [FormField](./FormField)

The **&lt;DATEPICKER/>** widget is a specialized type of [Form Field](./FormField) that opens a calendar style datepicker, and displays the date in an input field. **&lt;DATEPICKER/>** uses [DateFormat](https://api.flutter.dev/flutter/intl/DateFormat-class.html) class notation from Flutter.

#### Restrictions:
- The **&lt;DATEPICKER/>** format is 'yMd' by default. 
- The format can be changed with the `format` attribute.
- The format is independent of the type, a `type` of `datetime` will still output the `format` if it is set.
- The input and output formats will always be the same. If required to be different, using [evals](./eval) such as `todate()` and other methods of data manipulation is required.

## Attributes 
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| type | string | 'date'  | The type of datepicker to be displayed. Can be 'date', 'datetime', 'time', and 'yeartime'. |
| mode | string | 'calendar' | The display format of the datepicker calendar popup. Can be `input` or `calendar`. To disable the ability for the user to switch between display formats, use `inputonly` or `calendaronly`.  |
| tmode | string | 'input' | The display format of the datepicker time popup. Can be `input` or `dial`. To disable the ability for the user to switch between display formats, use `inputonly` or `dialonly`.  |
| format  | string | 'yMd' 'HH:mm' 'y/M/d HH:mm' | The expected format of the input and output of the widget. Will default if not specified or if `yMd`. Uses Flutters [`DateFormat`](https://api.flutter.dev/flutter/intl/DateFormat-class.html) class.  |
| newest | string | ''  | The newest date available when picking from the calendar in the expected format. |
| oldest | string | ''  | The oldest date available when picking from the calendar in the expected format. |
| clear  | bool   | false  | If the widget displays a clear field button |
| value2 | string | |  The initial or edited value of the upper date range field. The `value` field is the lower date range. Applies to `type="range"` only. |

## Attributes (style)
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| bordercolor | List | Theme | The bordercolor, ="enabled, disabled, focus, error" | |
| textcolor | List, colors | Theme | Input font color  ="enabled, disabled, hint, error" | |
| radius | int | 2 | The radius of the border. | |
| border | string | null | "outline", "none", null | |
| dense | bool | false | Set true for a more compact version of the input for small areas | |
| padding | int | 2 | The padding around the characters in the field. | |

## Examples

###### (*fig. a*)
A **&lt;DATEPICKER/>** that is opened.   
```xml
<FML title="DATEPICKER (example1)" linkable="true">
    <SCROLLER>
       <BOX center="true">
          <DATEPICKER id="dt1" type="datetime" />
          <VAR id="datetimeresult" value="{dt1.value}" />
          <VAR id="format" value="yyyy/MM/dd HH:mm" />
          <TEXT visible="=noe({datetimeresult})" value="Select a DateTime" />
          <TEXT value="=toDate({datetimeresult}, {format}, 'MM-dd-yyyy HH:mm')" />
          <TEXT value="=toDate({datetimeresult}, {format}, 'EEEE MMMM d, yyyy - h:mm a')" />
     </BOX>
  </SCROLLER>
</FML>
```

###### (*img. a*)
![Datepicker Example](https://fml.dev/images/docs/DATEPICKER-figa.png)

###### (*img. b*)
![Timepicker Example](https://fml.dev/images/docs/DATEPICKER-figb.png)


![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/datepicker-example1.xml)

## Other Widgets You May Find Useful:
- [Datasources](./Datasources)

