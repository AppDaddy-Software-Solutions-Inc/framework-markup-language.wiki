## Overview  <!-- omit in toc -->

[`ALARM`](./Alarm) is used in [`FORM`](./Form) to monitor user input and enable validation and/or feedback in real-time. For simple or individual cases, the `error` and `errortext` attributes can be used on the FormField.

#### Restrictions: 
Alarms (within a parent) and the parent itself must have unique ids
Alarms can be a child of any Form Field widget.

##### Children:
n/a

## Widget Parameters

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| id | string |   n/a  | id of the Alarm for referencing | ✔ |
| error | bool |   n/a  | Eval to trigger the alarm | ✔ |
| errortext | string |   n/a  | The error text to display when the alarm is sounding | ✔ |
| value | String |   n/a  | the value of the parent. This allows the {this} keyword to be used on the alarm | ✔ |

## Examples

###### Form with 3 fields checking the length of an input and for unique selections 
```xml
<FML>
    <FORM>
        <TYPEAHEAD id="typeahead2">
		<ALARM error="={this}=='yes'" errortext="This field is yes"/>
		<ALARM error="={this}=='no'" errortext="This field is no"/>

		<OPTION value="yes"/>
		<OPTION value="no"/>
		<OPTION value="clear"/>
	 </TYPEAHEAD>
    </FORM>
</FML>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/typeahead-example2.xml)

## Other Widgets You May Find Useful:
- [Form](./Form)
- [Eval](./Eval)
