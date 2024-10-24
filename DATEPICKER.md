## **&lt;DATEPICKER/>** : [FormField](./FormField)

The **&lt;DATEPICKER/>** widget is a specialized type of [Form Field](./FormField) that opens a calendar style datepicker, and displays the date in an input field. **&lt;DATEPICKER/>** uses the [date format](https://api.flutter.dev/flutter/intl/DateFormat-class.html) class notation from Flutter.

The **&lt;DATEPICKER/>** default date format is 'yMd' and can be changed using the **format** property. The format is independent of the type, a `type` of **datetime** will still output as **format** if it is set. The input and output **format**'s will always be the same. If required to be different, using [evaluation](./eval) functions such as **todate()** or other methods of data manipulation as required.

## Attributes 
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| type  | string | date  | The type of datepicker to be displayed. Valid entries are **date**, **datetime**, **time**, and **range**. |
| cmode  | string | calendar |  The mode of datepicker's calendar dialog. Valid entries are **calendar**, **calendaronly**, **input**, **inputonly** and **year**.  |
| tmode  | string | calendar |  The mode of datepicker's time dialog. Valid entries are **dial**, **dialonly**, **input**, and **inputonly**  |
| value | string |         | The initial or selected date or time. When **type="range"**, the **value** property holds the initial or selected lower date range. |
| value2 | string | |  The initial or selected upper date range. Applies to **type="range"** only. |
| tmode | string | 'input' | The display format of the datepicker time popup. Can be `input` or `dial`. To disable the ability for the user to switch between display formats, use `inputonly` or `dialonly`.  |
| format  | string | 'yMd' 'HH:mm' 'y/M/d HH:mm' | The input and output date format. Valid formats are defined [here](https://api.flutter.dev/flutter/intl/DateFormat-class.html).  |
| newest | string |   | The newest allowable date in **format** |
| oldest | string |   | The oldest allowable date in **format** |
| clear  | bool   | false  | If a default clear **value** button is displayed |

## Attributes (style)
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| border | string | all | "all", "underline", "none" | |
| bordercolor |   | Theme | The color of the dialog's border | |
| borderwidth | int | 1 | The width of the dialog's border | |
| radius | int | 5 | The radius of the border. | |
| textcolor | List, colors | Theme | Input font color | |
| showicon | bool | true | Set to false to hide the icon on the left | |

## Methods
| Name            | Description |
|-----------------|-------------|
|   open()        | Opens the date picker dialog. |

## Examples

###### Example #1: a simple date and time picker

```xml
<DATEPICKER id="dt1" type="datetime" margin="0" />    
<TEXT value="=toDate({dt1}, 'yyyy/MM/dd HH:mm', 'MM-dd-yyyy HH:mm')" visible="=!noe({dt1})" margin="5,0,0,0"/>
<TEXT value="=toDate({dt1}, 'yyyy/MM/dd HH:mm', 'EEEE MMMM d, yyyy - h:mm a')"  visible="=!noe({dt1})" margin="5,0,0,0"/>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/datepicker-example1.xml)

###### Example #2: a date picker

```xml
<DATEPICKER id="dt2" type="date" margin="0" />    
<TEXT value="=toDate({dt2}, 'yyyy/MM/dd', 'MM-dd-yyyy')"         visible="=!noe({dt2})" margin="5,0,0,0"/>
<TEXT value="=toDate({dt2}, 'yyyy/MM/dd', 'EEEE MMMM d, yyyy')"  visible="=!noe({dt2})" margin="5,0,0,0"/>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/datepicker-example2.xml)

###### Example #3: a time picker

```xml
<DATEPICKER id="dt3" type="time" margin="0" />    
<TEXT value="Time: {dt3}" visible="=!noe({dt3})" margin="5,0,0,0"/>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/datepicker-example3.xml)

###### Example #4: a date range picker

```xml
<DATEPICKER id="dt4" type="range" margin="0" />    
<TEXT value="Range: {dt4.value} to {dt4.value2}" visible="=!noe({dt4})" margin="5,0,0,0"/>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/datepicker-example4.xml)

###### Example #5: a date picker in "year" mode

```xml
<DATEPICKER id="dt5" type="date" mode="year" margin="0"/>    
<TEXT value="{dt5.value}" visible="=!noe({dt5})" margin="5,0,0,0"/>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/datepicker-example5.xml)

## Other Widgets You May Find Useful:
- [&lt;COLORPICKER/>](./ColorPicker)
- [Date Functions](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/eval/todate-example1.xml)


