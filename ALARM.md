The alarm widget can be embedded iside of any form any [`form field`](./FormField). The alrm is used primarily for display and validation purposes within a [&tl;FORM/>](./Form). The alarm's text field is displayed when its *value* evaluates to *true*.

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| error     | bool |   n/a  | Eval to trigger the alarm | ✔ |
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
