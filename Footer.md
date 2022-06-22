## Overview

The `FOOTER` widget is a specialized type of [`STACK`] that is a direct descendant of [`FML`]. `FOOTER` will always be positioned at the bottom of the page.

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
- To position widgets at the bottom of the page.

#### Ideals:
- When a persistent footer is needed to aid the user.

#### Restrictions:
- `FOOTER` will not paint if it is not a direct child of [`TEMPLATE`].
- [`POSITIONED`] is used to position children inside of the [`FOOTER`].


<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id    | String   | null     | The id of the widget used for databinding. |
| Visible  | Bool   | null     | The number of pixels from the top of the STACK's parent. |
| Color | String   | grey | The color of the widgets background. |
| height | Int   | 200 | The height of the footer. |






<br/>
<br/>


## Examples
<br/>

```xml

	<FOOTER height="60.0" color="grey">
			<POSITIONED bottom="10.0" right="125.0">
				<BUTTON onclick="scroll('left', 500);" >
					<ICON icon="arrow_back_ios" color="black"/>
					</BUTTON>
		</POSITIONED>
		
		<POSITIONED bottom="10.0" right="25.0">
				<BUTTON onclick="scroll('right', 500);">
					<ICON icon="arrow_forward_ios" color="black"/>
					</BUTTON>
		</POSITIONED>
		<POSITIONED bottom="0.0">
			<ROW halign="center" visible="eval({railcar.rowcount}&gt;0)">

				<BUTTON type="icon" enabled="eval(!{railcar.busy})" onclick="set('paged', {paged} - ({paged} > 1? 1: 0)); fire('railcar')">
					<ICON icon="navigate_before" color="white"/>
				</BUTTON>
				<PADDING top="4">
				<INPUT id="paged" value="1" allow="0-9" length="3" width="35" clear="false" onchange="fire('railcar')" halign="center" color="white"/> 
				</PADDING>
				<PADDING top="20" right="8">
				<TEXT label="of" color="white"/>
				</PADDING>
				<PADDING top="19">
				<TEXT label="{pageLast}" size="16" color="white"/>
				</PADDING>
				<BUTTON type="icon" enabled="eval(!{railcar.busy})" onclick="set('paged', {paged} + ({paged} == {pageLast}? 0: 1)); fire('railcar')">
					<ICON icon="navigate_next" color="white"/>
				</BUTTON>
				<PADDING top="20">
				<TEXT valign="end" label="{railcar.row} to {pageToFrom} of {railcar.rows} results" color="white"/>
				</PADDING>
			</ROW>
		</POSITIONED>
	</FOOTER>
	



```
###### (*fig. a*)
A [`FOOTER`] with databindings to create pagination for an api based [`TABLE`] paginator.   

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/FOOTER-figa.png)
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