## Overview

The [`FORM`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget wraps its children in a specialized container that allows postbrokers to interact with its children and contains unique attributes.

<br/>



#### Table Of Contents

- [Overview](#overview)
		- [Table Of Contents](#table-of-contents)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
- To designate a postable area.

#### Ideals:
- When an template has items that need to be saved or posted to a `POSTBOKER`.


#### Restrictions:
- [FORM] must be called by its ID if there are multiple forms on one template.
- The `dirty` property is set automatically when a field tied to a postbroker is edited. This can also be manipulated manually.


<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id  | String   | null   | The Id of the form used for databinding.  | . |
| Type | String  | 'false'  | The type of form being used.| |
| Mandatory | bool  | false  | If this form will pop an alert if not filled.| |
| Gps | bool  | false  | Submits a users gps location with the form if enabled.| |
| Oncomplete | String/Event  | null  | Shows a scrollbar over the scroller.| |
| Onfail | String/Event  | null  | Events to be executed if one or more POSTBROKERS tied to the form fail.| |
| Showexception | bool  | true  | If the system alert will pop on an exception.| |

<br/>
<br/>

## Properties
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Dirty  | bool   | false   | If the form is marked as dirty by its fields. Can be set and observed manually by using {id.dirty}.  | . |


<br/>
<br/>


## Examples
<br/>

```xml

<FORM id="form" oncomplete="alert('info','Save Success')" databroker="user" showexception="false">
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

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/FORM-figa.png)
###### (*img. a*)


<br/>
<br/>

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

<br/>
<br/>
<br/>



### Other Widgets You May Find Useful:
- [Locations Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget)
- [Databroker Widget]()
- [Framework Widgets](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Framework-Wrapped-Widgets)
<br/>
<br/>
<br/>