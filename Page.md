## Overview

The [`PAGE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget is a direct child of [`FORM`]. Within a [`FORM`] you can have multiple, vertically navigatable pages to house Form fields. 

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
- To group form fields in useable chunks for a [`FORM`].

#### Ideals:
- When a FORM has large amounts of needed data, especially in a mobile environment.


#### Restrictions:
- All [`FORM`] widgets must contain at least one page to house its fields.
- [`PAGE`] widgets can be navigated throughout manually by swiping/dragging horizontally, or using the page() event.


<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id  | String   | null   | The Id of the form used for databinding.  | . |
| Visible | String  | 'false'  | The type of form being used.| |
| Mandatory | bool  | false  | If this page will pop an alert if its fields are not filled.| |

<br/>
<br/>


<br/>
<br/>


## Examples
<br/>

```xml

<TEMPLATE>
	<COLUMN>
		<BUTTON onclick="page('next')" label="Page 2"/>
		<CARD width="500" height="500">
			<FORM id="form" oncomplete="alert('info','Save Success')" databroker="user" showexception="false">
				<POSTBROKER id="save" url="/api/user/update" type="1" root="USER" showexception="false"/>	
				<PAGE>
					<PADDING all="20">
						<INPUT id="user_first_name" hint= " First Name" value="{user.user_first_name}" post="true"/>
					</PADDING>
				</PAGE>
				<PAGE id="secondPage">
					<PADDING all="20">
						<INPUT id="user_last_name" hint=" Last name" value="{user.user_last_name}" post="true"/>
					</PADDING>
					<PADDING all="20">
						<INPUT id="user_display_name" hint=" Display Name" value="{user.user_display_name}" post="true"/>
					</PADDING>
				</PAGE>

			</FORM>
		</CARD>
	</COLUMN>
</TEMPLATE>
```
###### (*fig. a*)
A [`FORM`] with multiple [PAGE] widgets and a button that calls the second page.   

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/PAGE-figa.png)
###### (*img. a*)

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