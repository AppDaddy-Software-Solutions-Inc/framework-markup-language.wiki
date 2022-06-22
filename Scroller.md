## Overview

The [`SCROLL`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget creates a scrollable box around its children. allowing the user to access the entire childs dimensions.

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
- To allow an area to become scrollable.

#### Ideals:
- When a child with larger realestate needs to be fit within a smaller area.
- When a child overflows and has inaccessable items during resize.

#### Restrictions:
- The SCROLL Widget should only be used when needed, as it can interfere with the scrolling flow of a page. Consider more windows or a realestate friendly alternative.


<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id   | String   | null   | The ID of the widget used for databinding.  | . |
| Layout | String   | column | Direction to be scrollable + children laid out, can be `column`, `col` or `row`.  | . |
| Scrollbar | bool  | null  | Shows a scrollbar over the scroller. If true, it will show all the time, if null, it will show when scrolled.| |
| center             | Bool |  false | The widgets children will be centered. `halign` and `valign` override this in their respective directions. |
| halign             | String | start | The horizontal alignment of the children. In all cases this can be 'start', 'top', 'end', 'bottom', 'center'. |
| valign             | String | start | The vertical alignment of the children. In all cases this can be 'start', 'top', 'end', 'bottom', 'center'. |

<br/>
<br/>


## Examples
<br/>

```xml
<TEMPLATE>
<CONTAINER width="200" height="30">
<SCROLLER direction="horizontal">
	<ROW>
		<ICON color="black" icon="save"/>
		<ICON color="blue" icon="save"/>
		<ICON color="yellow" icon="save"/>
		<ICON color="green" icon="save"/>
		<ICON color="grey" icon="save"/>
		<ICON color="blue" icon="save"/>
		<ICON color="orange" icon="save"/>
	</ROW>
</SCROLLER>
</CONTAINER>
</TEMPLATE>
```
###### (*fig. a*)
A [`SCROLLER`] with `ICONS` that is wrapping a `ROW` in a fixed size `CONTAINER`.   

<br/>
<br/>

![Map Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/tree/main/doc/img/SCROLLER-figa.png)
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