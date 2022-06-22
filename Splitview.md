## Overview

The [`SPLITVIEW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget creates a vertical or horizontal(future) split screen and sizes its split based on ratio. Its view children are housed in two [VIEW] wrappers. The split has a draggable bar that can be adjusted to the users liking.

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
- To have two dynamically sizable windows for things such as a tree navigation system.

#### Ideals:
- When a user needs two windows that both can be resized in relation to another. 

#### Restrictions:
- [`SPLITVIEW`] only supports two windows.
- Windows in SPLITVIEW will always be resizable based on ratio of one to the other. 
- To designate each of the two views, we use <`VIEW`> as a child of [`SPLITVIEW`]
- For fixed multiwindow display or for more than 2 [`FRAMEWORK`] windows consider using [`TABVIEW`]



<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id  | String   | null   | The Id of the form used for databinding.  | . |
| Ratio | String  | 0.5  | the ratio of the first window to the second on startup.| |
| Visible | bool  | true | If the widget is visible.| |
| Direction (future) | String  | `vertical`  | Designated the direction of the split, `horizontal` or `vertical`.| |


<br/>
<br/>
<br/>


## Examples
<br/>

```xml

<!--THIS WILL BE THE NEW MAIN MENU-->
<TEMPLATE>
<!--THIS WILL BE THE "HEADER" for the whole application-->
<HEADER maxheight="80">

</HEADER>

<SPLITVIEW direction="horizontal" ratio=".18">
	<VIEW>
	<CARD color="white" bordercolor="black">
		<TREE>
			<NODE label="System Maintenence">
			<NODE label="Users">
			<NODE label="User List Canada" expanded="false" onclick="open('USER01L')"/>
			</NODE>
			</NODE>
			<NODE label="Railcars" expanded="false">
			<NODE label="Railcar List" expanded="false" onclick="open('GRID-RAIL-1-TREE')"/>
			</NODE>
			<NODE label="Management">
			<NODE label="Pre-loads" expanded="false" onclick="page('DEMO-ECSANDY')"/>
			</NODE>
		</TREE>	
	</CARD>
	</VIEW>

	<VIEW>
	<CARD bordercolor="black">
		<TABVIEW tabbar="false">
			<TAB id="splash" url="MAIN"/>
		</TABVIEW>		
	</CARD>
	</VIEW>
</SPLITVIEW>
```
###### (*fig. a*)
A [`SPLITVIEW`] with an opening ratio, a TREEVIEW on the left, and a TABVIEW on the right.   

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/SPLITVIEW-figa.png)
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