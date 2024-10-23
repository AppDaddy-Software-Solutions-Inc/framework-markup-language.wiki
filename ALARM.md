## Name : [Inherited](./Inherited)


#### Restrictions:

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
|                 |        |         | 

The alarm widget is embedded inside of a [`form field`](./FormField) and is used to display validation messages and for validating a [&lt;FORM/>](./Form) when completed. 

The alarm is considered to be *alarming* when its *value* attribute evaluates to *true*. Forms cannot be completed if one or more of its form fields are in an *alarming* state.

If multiple alarms are specified, alarms are executed in the order in which they are listed and execution stops if the alarm is *alarming*.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| value           | string |   n/a   | An evaluation string which must evaluate to a boolean value. The evaluation strings result is reflected in the  alarm's *alarming* property  | ✔ |
| text | string   |    | The text to display when in the *alarming* state | ✔ |

## Properties
| Name            | Values | Default | Description |
|-----------------|--------|---------|-------------|
| alarming        | boolean | false | Set by the evaluation string             |

## Events
| Name            | Description |
|-----------------|-------------|
| onalarm         | Fires when the *alarming* state changes from false to true. | 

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
