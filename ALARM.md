## Name : [Inherited](./Inherited)


#### Restrictions:

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
|                 |        |         | 

The alarm widget can be embedded iside of any form any [`form field`](./FormField). The alrm is used primarily for display and validation purposes within a [&lt;FORM/>](./Form). The alarm's text field is displayed when its *value* evaluates to *true*. Forms typically cannot be completed if any one of its fields contain an alarm which is in an *alamring* state.

If multiple alarms are specified, alarms are executed in the order they are defined and execution stops if the alarm is *alarming*.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| value           | string |   n/a   | An evaluation string which must evaluate to a boolean value. The result is saved in the alarm's *alarming* property  | ✔ |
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

###### Form with 3 fields checking the length of an input and for unique selections 
```xml
<FML>
    <FORM>
        <TYPEAHEAD id="typeahead2">
		<ALARM value="={this}=='yes'" text="This field is yes"/>
		<ALARM value="={this}=='no'"  text="This field is no"/>

		<OPTION value="yes"/>
		<OPTION value="no"/>
		<OPTION value="clear"/>
	 </TYPEAHEAD>
    </FORM>
</FML>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/typeahead-example2.xml)

## Other Widgets You May Find Useful:
- [&LT;FORM/>](./Form)
- [Evaluation](./Eval)
