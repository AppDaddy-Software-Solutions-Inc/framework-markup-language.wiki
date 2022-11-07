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
- To designate a postable area.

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

## Examples

```xml

<FORM id="form" oncomplete="alert('info','Save Success')" Datasource="user" showexception="false">
	<POSTBROKER id="save" url="/api/user/update" type="1" root="USER" showexception="false"/>	
		<PAGE>
				<PADDING all="20">
					<INPUT id="user_first_name" hint= " First Name" value="{user.user_first_name}" post="true"/>
				</PADDING>
				<PADDING all="20">
					<INPUT id="user_last_name" hint=" Last name" value="{user.user_last_name}" post="true"/>
				</PADDING>
				<PADDING all="20">
					<INPUT id="user_display_name" hint=" Display Name" value="{user.user_display_name}" post="true"/>
				</PADDING>
		</PAGE>
	</FORM>
```
###### (*fig. a*)
A [`FORM`] with fields and an alert when the form completes.   

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/FORM-figa.png)
###### (*img. a*)

```xml
<POSITIONED right="0" bottom="-5">
	<ROW>
	<STACK>
	<BUTTON onclick="complete()" color="transparent" enabled="{form.dirty}">
	     <TOOLTIP text="save page">
		 <ICON icon="save" color="eval('{form.dirty}'=='true'?'white':'grey')"/>
	     </TOOLTIP>
	</BUTTON>
	</STACK>
	<BUTTON onclick="set('form.dirty', 'false');fire('user', 'true');" color="transparent">
             <ICON icon="refresh" color="white"/>
        </BUTTON>
	</ROW>
</POSITIONED>
```
###### (*fig. b*)
An example of checking and setting the `dirty` property on a form and firing the broker to refresh the data.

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
