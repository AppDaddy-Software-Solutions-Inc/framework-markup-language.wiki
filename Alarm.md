## Overview  <!-- omit in toc -->

[`ALARM`](./Alarm) is used in [`FORM`](./Form) to monitor user input and enable validation and/or feedback in real-time. For simple or individual cases, the `error` and `errortext` attributes can be used on the FormField.

#### Table of Contents <!-- omit in toc -->
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
      - [Children:](#children)
- [Widget Parameters](#widget-parameters)
- [Examples](#examples)
        - [Form with 3 fields checking the length of an input and for unique selections](#form-with-3-fields-checking-the-length-of-an-input-and-for-unique-selections)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

   
## Usage
Alarms are great for guiding user input within and including the [`FORM`](./Form). You can indicate to a user when an invalid/notable value has been entered and the user can take action based on that feedback. It can also be used to add a pre-emptive level of validity to forms on the client side.

#### Ideals:
Alarms are used to indicate incorrect values within a FormField. Any field can have multiple alarms, but will only display one error text from the first ALARM in order of declaration. 

#### Restrictions: 
Alarms (within a parent) and the parent itself must have unique ids
Alarms can be a child of the following widgets:
- [Checkbox](./Checkbox)
- [Datepicker](./Datepicker)
- [Input](./Input)
- [Radio](./Radio)
- [Scribble](./Scribble)
- [Select](./Select)
- [Slider](./Slider)
- [Switch](./Switch)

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

## Other Widgets You May Find Useful:
- [Form](./Form)
- [Eval](./Eval)
