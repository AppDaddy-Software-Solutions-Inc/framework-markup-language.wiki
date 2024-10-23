## &lt;ALARM/> : [Widget](./Widget)

The alarm widget is embedded inside of any [FormField](./FormField) widget. The alarm widget is used to display validation messages and for validating a parent [&lt;FORM/>](./Form) during *submit()*. 

The alarm is considered to be *alarming* when its *value* is *true*. Forms cannot be submitted if one or more of its fields are in an *alarming* state.

If multiple alarms are specified, alarms are executed in the order in which they are defined and execution stops if the alarm is *alarming*.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| value           | string |   n/a   | An evaluation string which must evaluate to a <b>boolean</b> value. The result is reflected in the alarm's <b>alarming</b> property  | ✔ |
| text | string   |    | The text to display when in the <b>alarming</b> state | ✔ |

## Properties
| Name            | Values | Default | Description |
|-----------------|--------|---------|-------------|
| alarming        | boolean | false | Automatically set by the <b>value</b> attribute evaluation result |

## Events
| Name            | Description |
|-----------------|-------------|
| onalarm         | Fires when the <b>alarming</b> state changes from false to true. | 

## Examples

###### *Example #1 : multiple alarms within a [&LT;TYPEAHEAD/>](./TypeAhead)

```xml
<FML>
        <TYPEAHEAD id="typeahead2">
		<ALARM value="={this}=='yes'" text="This field is yes"/>
		<ALARM value="={this}=='no'"  text="This field is no"/>

		<OPTION value="yes"/>
		<OPTION value="no"/>
		<OPTION value="clear"/>
	 </TYPEAHEAD>
</FML>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/typeahead-example2.xml)

## Other Widgets You May Find Useful:
- [&LT;FORM/>](./Form)
- [Evaluation](./Eval)
