## Overview

The [`SCRIBBLE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget allows a user to draw within the widget and is a form field. [`SCRIBBLE`] drawings can be saved to a [`POSTBROKER`] as UTF8 encoded PNG images.

<br/>



#### Table Of Contents

- [Overview](#overview)
		- [Table Of Contents](#table-of-contents)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Databroker Attributes](#databroker-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
				- [(*fig. b*)](#fig-b)
				- [(*img. b*)](#img-b)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
The [`SCRIBBLE`] widget is used to provide a drawing canvas for items such as signatures on mobile.  
#### Ideals:
- To provide a drawable area for users.
- To save signatures to a database.

#### Restrictions:
- ['SCRIBBLE'] will save as a UTF8 string.

<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | String   | null   | The id of the widget used for databinding. | ✔ |
| enabled         | bool | true | If the widget is interactable. |  |
| editable        | bool | true | If the widget is editable. |
| value           | utf8  | null |   The UTF8 encoded string of the .png file  |
| mandatory       | bool   | false |   If the widget will allow the form to post if the value is null.  |
| post            | bool | null | If the widget will post when visible="false", visible="true" or at all. |


<br/>
<br/>

## Examples

<br/>

```xml
<TEMPLATE mandatory="false" id="GPS" version="2" type="1" title="GPS FORM">
	<POSTBROKER url="fake" id="post">
		<BODY>
			<data>{sign.value}</data>
		</BODY>
</POSTBROKER> 

<CARD width="100%">
<CONTAINER height="80"/>


		<SCRIBBLE id="sign"/>
		<BUTTON label="Post" onclick="post('post')" color="grey"/>

	</CARD>
		
</TEMPLATE>
```
###### (*fig. a*)
A [SCRIBBLE] widget with a posting body.   

<br/>
<br/>

![Example]()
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