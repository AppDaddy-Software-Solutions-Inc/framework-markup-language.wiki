## &lt;ALARM/> : [Widget](./Widget)

The alarm widget can be embedded inside of any [form field](./FormField) widget. It is used to display validation messages and for validating it's parent [&lt;FORM/>](./Form) during the <b>submit()</b> phase. 

The alarm is considered to be <b>alarming</b> when its <b>alarm</b>'s value is <b>true</b>. Forms cannot be submitted if one or more of its fields are in an <b>alarming</b> state.

If multiple alarms are specified, they are executed in the order in which they are defined and execution stops when the first alarm in the <b>alarming</b> state is encountered. This becomes the active alarm and the [&lt;FORM/>](./Form)'s <b>alarm</b> attribute is set to the <b>id</b> of the alarm and its <b>alarming</b> state set to <b>true</b>.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| type            | string | generic | Alarm types include <b>generic</b>, <b>validation</b> and <b>mandatory</b>. There can only be one <b>validation</b> or <b>mandatory</b> alarm on any form field. <br><br><b>Mandatory</b> alarms are automatically created when a [form field](./FormField)'s <b>mandatory</b> attribute is set to <b>true</b>. Creating a <b>mandatory</b> alarm provides a way to override the default mandtory alarm text displayed when the field is left empty. <br><br><b>Validation</b> alarms are automatically created for [form field](./FormField)'s that allow specific types, like <b>type="phone"</b> on an [&lt;INPUT/>](./Input) widget. Creating a <b>validation</b> alarm provides a way to override the default error text that is displayed when the field fails validation.|  |
| alarm           | string |   n/a   | An evaluation string which must evaluate to a <b>boolean</b>. The result is reflected in the alarm's <b>alarming</b> property  | ✔ |
| text | string   |    | The text to display when in the <b>alarming</b> state |  |

## Properties
| Name            | Values | Default | Description |
|-----------------|--------|---------|-------------|
| value        |        |         | The <b>value</b>, *{this}* or *{this.value}* property holds the alarm's parent [form field](./FormField) <b>value</b> and can be used in the <b>alarm</b> string as shown in *example #1* below. |

## Events
| Name            | Description |
|-----------------|-------------|
| onalarm         | A list of `;` seperated action(s) to execute when the <b>alarming</b> state changes to <b>true</b>. | 

## Examples

###### Example #1 : multiple alarms within a [&LT;TYPEAHEAD/>](./TypeAhead)

```xml
<TYPEAHEAD id="typeahead2">
    <OPTION value="clear"/>
    <OPTION value="yes"/>
    <OPTION value="no"/>

    <ALARM alarm="={this}=='yes'" text="You selected ** YES **"/>
    <ALARM alarm="={this}=='no'"  text="You selected ** NO **"/>
</TYPEAHEAD>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/typeahead-example2.xml)

## Other Widgets You May Find Useful:
- [&LT;FORM/>](./Form)
- [Evaluation](./Eval)
