## &lt;ALARM/> : [Widget](./Widget)

The alarm widget can be embedded inside of any [FormField](./FormField) widget. It is used to display validation messages and for validating it's parent [&lt;FORM/>](./Form) during <b>submit()</b>. 

The alarm is considered to be <b>alarming</b> when its <b>value</b> is <b>true</b>. Forms cannot be submitted if one or more of its fields are in an <b>alarming</b> state.

If multiple alarms are specified, alarms are executed in the order in which they are defined and execution stops if the alarm is <b>alarming</b>.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| value           | string |   n/a   | An evaluation string which must evaluate to a <b>boolean</b> value. The result is reflected in the alarm's <b>alarming</b> property  | ✔ |
| text | string   |    | The text to display when in the <b>alarming</b> state |  |

## Properties
| Name            | Values | Default | Description |
|-----------------|--------|---------|-------------|
| alarming        | boolean | false | Automatically set by the <b>value</b> evaluation result |

## Events
| Name            | Description |
|-----------------|-------------|
| onalarm         | A list of `;` seperated action(s) to execute when the <b>alarming</b> state changes to <b>true</b>. | 

## Examples

###### *Example #1 : multiple alarms within a [&LT;TYPEAHEAD/>](./TypeAhead)

```xml
<TYPEAHEAD id="typeahead2">
    <OPTION value="clear"/>
    <OPTION value="yes"/>
    <OPTION value="no"/>

    <ALARM value="={this}=='yes'" text="You selected yes"/>
    <ALARM value="={this}=='no'"  text="You selected no"/>
</TYPEAHEAD>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/typeahead-example2.xml)

## Other Widgets You May Find Useful:
- [&LT;FORM/>](./Form)
- [Evaluation](./Eval)
