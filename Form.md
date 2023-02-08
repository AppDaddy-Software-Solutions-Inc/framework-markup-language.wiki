## Overview

The [`FORM`](./Form) widget wraps its children in a specialized container that allows [`POST`](./Post) to interact with it's children. [`FORM`](./Form) adds additional behaviors to `FormField` children as well as automatically builds a [`POST`](./Post) `body` using the `FormField`'s `id`s and `value`s.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Properties](#properties)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
				- [(*fig. b*)](#fig-b)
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
| gps | bool  | false  | Submits a users gps location with the form if enabled.| |
| oncomplete | string/Event  | null  | Shows a scrollbar over the scroller.| |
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
| complete()      |        | Completes the form and fires ll poost brokers to submit the infomation. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.complete() | |
| clear()      |        | Clears all input fields in the form. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.clear() | |
| validate()      |        | Validates the form. Stops the event stream if validatiuon fails. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.validate() | |


## Examples


```xml
   <FML>
   
	<POST id="post" onsuccess="toast('Check Saved', '5');back();" url="api/posttestdata" root="Row"/>
	<GET id="formdata" url="api/gettestdata"/>
	
	<FORM post="post" id="form">

		<COL>
		
		<TEXT label="Amount" size="16" weight="bold"/>
		<ROW left="15" valign="center" visible="{F20014:0}">
		
			<SLIDER id="FIELD2" color="blue" minimum="0" maximum="3" divisions="3" value="={formdata.data.FIELD2} ?? 0" width="300" range="false"/>
			<BOX bordercolor="={FIELD2} == 0 ? 'green' : {FIELD2} == 1 ? 'yellow' : {FIELD2} == 2 ? 'orange' : {FIELD2} == 3 ? 'red' : 'black'" center="true" borderwidth="2" border="all" radius="25" width="40" height="40">
				<TEXT value="{FIELD2}" size="25"/>
			</BOX>

		</ROW>
		
		<CHECK id="FIELD3" value="{formdata.data.FIELD3}">
			<OPTION  value="false" label="N/A"/>
		</CHECK>
		
		<BOX height="30"/>
		
		<BUTTON onclick="complete();" radius="8">
			<BOX halign="center" elevation="4" valign="center" width="43%" height="50" color="#162066">
				<ROW halign="center" valign="center" height="100%">
					<Text label="Save" bold="true" color="white" size="17"/>
				</ROW>
			</BOX>
		</BUTTON>
		</COL>
	</FORM>
</FML>
```
###### (*fig. a*)
An example of a form that can both save and retrieve data.

###### (*Form*)
![Simple FORM example](https://fml.dev/assets/images/docs/FORM-figa.png)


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
