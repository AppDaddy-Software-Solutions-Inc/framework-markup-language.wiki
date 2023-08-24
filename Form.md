## Overview

The [`FORM`](./Form) widget wraps its children in a specialized box that allows [`POST`](./Post), datasources, and events such as `validate()`, `complete()` and `save()` to interact with it's children in bulk. [`FORM`](./Form) adds additional behaviors to `FormField` children as well as automatically building a [`POST`](./Post) `body`, and filling the fields based on returned data from Datasources using the `FormField`'s `id`s and `value`s. Using the autobuilding to post a FORM also allows for additional metadata to be included as attributes on the posting body.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Properties](#properties)
- [Methods](#methods)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*fig. a*)](#fig-a-1)
				- [(*Form*)](#form)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
- To designate an area that FormField features are needed, such as automatic posting body generation, `dirty` flags, and `error` notification.

#### Ideals:
- When an template has items that need to be saved or posted to a [`POST`](./Post).

#### Restrictions:
- [`FORM`](./Form) must be called by its `id` if there are multiple forms on one template.
- The `dirty` property is set automatically when a field tied to the form is edited. This can also be manipulated manually.
- A [`FORM`](./Form) can only be turned into a posting body by using the `complete()` event.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id  | string   | null   | The Id of the form used for databinding.  | . |
| post | string | null | The `POST` widget that will be used to build the body of the form and send the data.| |
| type | string  | 'false'  | The type of form being used.| |
| mandatory | bool  | false  | If this form will pop an alert if not filled.| |
| geocode | bool  | false  | Submits a users gps location on each field with the form if enabled.| |
| oncomplete | string/Event  | null  | Executes an event string when the complete() event is successful.| |
| onfail | string/Event  | null  | Events to be executed if one or more POSTBROKERS tied to the form fail.| |
| showexception | bool  | true  | If the system alert will pop on an exception.| |

## Properties
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| dirty  | bool   | false   | If the form is marked as dirty by its fields. Can be set and observed manually by using {id.dirty}.  | . |

## Methods
| Name            | Type   | Description |
|-----------------|--------|-------------|
| save()          |        | Saves the form to the local hive for later processing. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.save() | |
| complete()      |        | Completes the form and fires the post brokers to submit field data. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.complete() | |
| clear()      |        | Clears all input fields in the form. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.clear() | |
| validate()      |        | Validates the form. Stops the event stream if validatiuon fails. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.validate() | |


## Examples


```xml
   <FML>
   
	<POST id="post" url="resources/formdata.xml"/>
	<GET id="data" url="resources/formdata.xml"/>

	<FORM id="form" halign="start" mandatory="true" data="data" post="post" geocode="true">

			<INPUT id="input1">
				<ALARM error="={this}=='b'" errortext="This field is b"/>
			</INPUT>

			<DATEPICKER id="date2">
				<ALARM error="={this}=='5/29/2023'" errortext="This date is unacceptable"/>
			</DATEPICKER>

			<SELECT id="select2">

				<ALARM id="almno" error="={this}=='no'" errortext="This field is no"/>
				<ALARM id="almyes" error="={this}=='yes'" errortext="This field is yes"/>
				<OPTION value="yes"/>
				<OPTION value="no"/>
				<OPTION value="clear"/>
			</SELECT>

			<TYPEAHEAD id="typeahead2">
				<ALARM error="={this}=='yes'" errortext="This field is yes"/>
				<ALARM error="={this}=='no'" errortext="This field is no"/>
				<OPTION value="yes"/>
				<OPTION value="no"/>
				<OPTION value="clear"/>
			</TYPEAHEAD>
			
			<RADIO id="r1">
				<ALARM error="={this}=='no'" errortext="This field is no"/>
				<OPTION value="yes"/>
				<OPTION value="no"/>
			</RADIO>
			
			<CHECK id="c1">
				<ALARM error="={this:0}=='no'" errortext="no was selected first"/>
				<OPTION value="yes"/>
				<OPTION value="no"/>
			</CHECK>

			<BTN label="Complete" onclick="form.complete()"/>
	</FORM>
</FML>
```
###### (*fig. a*)
An example of a form that can both save and retrieve data. All fields are made to be mandatory, and posting will be blocked if not filled out.

```xml
<FORM>
  <input1 type="INPUT">value is here</input1>
  <date2 type="DATEPICKER">5/30/2023</date2>
  <select2 type="SELECT" latitude="43.653226" longitude="-79.3831843" altitude="0" epoch="1685719239559" time="2023-06-02 11:20:39.559">clear</select2>
  <typeahead2 type="TYPEAHEAD">clear</typeahead2>
  <r1 type="RADIO">no</r1>
  <c1 type="CHECK" latitude="43.653226" longitude="-79.3831843" altitude="0" epoch="1685719240223" time="2023-06-02 11:20:40.223">no</c1>
</FORM>
```

###### (*fig. a*)
An example of a the automatic built posting body using complete(). The data body must contain the element names that match the ID's


###### (*Form*)
![Simple FORM example](https://fml.dev/images/docs/FORM-figb.png)


## Other Widgets You May Find Useful:
- [Datasources](./Datasources)
- [`POST`](./Post)
- [`CHECKBOX`](./Checkbox)
- [`DATEPICKER`](./Datepicker)
- [`INPUT`](./Input)
- [`RADIO`](./Radio)
- [`SCRIBBLE`](./Scribble)
- [`SELECT`](./Select)
- [`SLIDER`](./Slider)
- [`SWITCH`](./Switch)
