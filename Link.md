## Overview

The [`LINK`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget creates a clickable wrapper that directs a user to a `url`.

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
-To direct the user to another page.

#### Ideals:
-When a custom navigation item is needed.

-When an external page is required to be opened.

#### Restrictions:
-If the `url` links to an external page it will open it in a new browser tab.


<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id    | String   | null     | The id of the widget used for databinding. |
| url | String  | null  | The url the image will be retrieved from. |
| enabled | bool  | 'true'  | Whether or not you can click the link. |


<br/>
<br/>


## Examples
<br/>

```xml
<TEMPLATE>
<LINK url="TABLE.xml">
	<PADDING all="20">
		<IMAGE opacity="0.5" fit="height" height="150" url="background.png"/>
	</PADDING>
</LINK>
</TEMPLATE>

```
###### (*fig. a*)
A link navigating to an internal `url`, openining the page as a part of the current stack.   

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/LINK-figa.png)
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