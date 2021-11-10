## Overview

The [`VIEW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget is a direct child of [`SPLITVIEW`] and wraps the children of each of its two views.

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
- To define each set of children for the [`SPLITVIEW`] widget.

#### Ideals:
- As a functional wrapper to allow SPLITVIEW to determine its group of windows. 

#### Restrictions:
- [`SPLITVIEW`] only supports two [VIEW] widgets.
- The VIEW widgets are processed in order when rendered. First will be top/left second will be bottom/right depending on splitviews direction.




<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id  | String   | null   | The Id of the form used for databinding.  | . |
| Visible | bool  | true | If the widget is visible.| |



<br/>
<br/>
<br/>


## Examples
<br/>

```xml

<SPLITVIEW direction="horizontal" ratio=".18">

	<VIEW>
	<CARD color="white" bordercolor="black">
	</CARD>
	</VIEW>

	<VIEW>
	<CARD bordercolor="black">	
	</CARD>
	</VIEW>

</SPLITVIEW>
```
###### (*fig. a*)
A [`SPLITVIEW`] with its [VIEW] widgets and an opening ratio of 0.18.   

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