## Overview

The [`POSITIONED`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget allows you to position any child within its parent if it is a direct descendant og  [`STACK`], [`TEMPLATE`] or [`HEADER`].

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
-To position widgets.

#### Ideals:
-When items are needed to be stacked on top of eachother.

-When items need small adjustments over a full screen are.

#### Restrictions:
-Consider using [`ROW`] and [`COLUMN`] with [`PADDING`] for most layout scenarios that do not require overlay of widgets.

-[`POSITIONED`] only works with widgets that are a direct child of [`STACK`], [`HEADER`], or [`TEMPLATE`].


<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id    | String   | null     | The id of the widget used for databinding. |
| Top  | String   | null     | The number of pixels from the top of the STACK's parent. |
| Left  | String   | null     | The number of pixels from the left of the STACK's parent. |
| Right  | String   | null     | The number of pixels from the right of the STACK's parent. |
| Bottom  | String   | null     | The number of pixels from the bottom of the STACK's parent. |
| xoffset | String   | null     | The amount of offset on the x axis from the center. |
| yoffset  | String   | null     | The amount of offset on the y axis from the center. |
| depth | String   | null     | The depth of the widget in the stack. By default it is the order rendered. |



<br/>
<br/>


## Examples
<br/>

```xml
<SHAPE width="100%" color="blue" height="50">
<STACK>
	<POSITIONED bottom="0.0" right="25.0">
	<TOOLTIP text ="refresh page">
	<BUTTON onclick="fire('ITEM')" color="transparent">
		<ICON color="black" icon="refresh" size="25"/>
	</BUTTON>
	</TOOLTIP>
	</POSITIONED>
						
	<POSITIONED bottom="0.0" right="100.0">
	<TOOLTIP text ="delete qualifier">
	<BUTTON onclick="complete('TABLE');" enabled='{TABLE.dirty}'>
		<ICON icon="delete" color="eval('{TABLE.dirty}'=='true'?'red':'grey')"/>
	</BUTTON>
	</TOOLTIP>
	</POSITIONED>
</STACK>
</SHAPE>

```
###### (*fig. a*)
A link navigating to an internal `url`, openining the page as a part of the current stack.   

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/POSITIONED-figa.png)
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