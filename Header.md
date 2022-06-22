## Overview

The [`HEADER`] widget is a specialized type of [`STACK`] that is a direct descendant of [`TEMPLATE`]. [`HEADER`] will always be positioned at the top of the page, and contains unique attributes.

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
-To position widgets at the top of the page.

#### Ideals:
-When a dynamic header is needed to aide a user.

#### Restrictions:
-[`HEADER`] will not paint if it is not a direct child of [`TEMPLATE`].

-[`POSITIONED`] is used to position children inside of the [`HEADER`].


<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id    | String   | null     | The id of the widget used for databinding. |
| Visible  | Bool   | null     | The number of pixels from the top of the STACK's parent. |
| Color | String   | null     | The color of the widgets background. |
| Minheight | Int   | Int  | The minimum height of the widget when it collapses on scroll. |
| Maxheight | Int   | null     | The maximum height the widget will start out as. |




<br/>
<br/>


## Examples
<br/>

```xml
<HEADER minheight="20" maxheight="eval('{title}' != '' ? '70' : '20')" color="eval('{bg}' != '' ? '{bg}' : '#020c26')">
<IMAGE width="100%" height="100%" url="splashopacityless.png"/>
<POSITIONED bottom="0.0">
<SHAPE color="#020c26" width="100%" height="30"/>
</POSITIONED>
	<ROW halign="center" valign="center">
		<COLUMN halign="center" valign="center">
			<TEXT size="28" color="eval('{fg}' != '' ? '{fg}' : 'white')">
				<LABEL>{title}</LABEL>
			</TEXT>
		</COLUMN>
	</ROW>
	<POSITIONED bottom="-15.0" left="2">
	<BUTTON type="icon" onclick="back()" size="20">
	<ICON icon="arrow_back" color="white" size="20"/>
	</BUTTON>
	</POSITIONED>
	<POSITIONED bottom="3.0" left="40">
		<BREADCRUMB backgroundcolor="eval('{bg}' != '' ? '{bg}' : '#020c26')" color="eval('{fg}' != '' ? '{fg}' : 'white')" height="20"/>
	</POSITIONED>
</HEADER>



```
###### (*fig. a*)
A HEADER with databindings to use dynamically with [`INCLUDE`].   

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/HEADER-figa.png)
###### (*img. a*)

<br/>
<br/>


```xml
	 <INCLUDE url="HEADER?title=Main Menu"/>


```
###### (*fig. b*)
The [`INCLUDE`] used for *img. a*.   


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