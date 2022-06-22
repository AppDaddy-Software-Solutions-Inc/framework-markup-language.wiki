## Overview

The [`TABVIEW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget creates a seperate [`FRAMEWORK`] that opens other pages within it and dynamically creates tabs to view these pages. The [`TABVIEW`] has a `tabbutton` that shows the items in a collapsable [`POPOVER`] if they overflow the screen, or all items if the `tabbar` attribute is false. 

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
- To define a tab based navigation area.

#### Ideals:
- As a secondary window or primary window for tab based navigation.
- Works well with [`TREEVIEW`] and [`SPLITVIEW`]
- The open() event will trigger the window to open in the [`TABVIEW`], if a [`TABVIEW`] is present in the template and modal is false. 

#### Restrictions:
- [`TABVIEW`] currently wont allow opening navigation within a single tab, it will open the page in a new tab within the [`TABVIEW`].
- [`TAB`] widgets defined with [`TABVIEW`] will open automatically on startup.




<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id  | String   | null   | The Id of the form used for databinding.  | . |
| Visible | bool  | true | If the widget is visible.| |
| tabbar  | bool   | true   | Whether or not to show the tab bar.  | . |
| tabbutton | bool  | true | Whether or not to show the dropdown tab button.| |




<br/>
<br/>
<br/>


## Examples
<br/>

```xml

<SPLITVIEW direction="horizontal" ratio=".18">
	
	<VIEW>
	<CARD color="white" bordercolor="black">
	<TREEVIEW>
		<NODE label="System Maintenence">
		<NODE label="Users">
		<NODE label="User List Canada" expanded="false" onclick="open('USER01L-TREE?title=User List')"/>
		</NODE>
		</NODE>
		<NODE label="Railcars" expanded="false">
		<NODE label="Railcar List" expanded="false" onclick="open('GRID-RAIL-1-TREE?title=Rail List')"/>
		</NODE>
		<NODE label="East Chicago Management">
		<NODE label="Pre-loads" expanded="false" onclick=""/>
		</NODE>	
	</TREEVIEW>	
		</CARD>
	</VIEW>
	
	<VIEW>
	<CARD bordercolor="black">
		<TABVIEW>

			<TAB id="splash" url="SPLASH"/>
		</TABVIEW>		
	</CARD>
	</VIEW>
	
</SPLITVIEW>
```
###### (*fig. a*)
A [`TABVIEW`] with its [TAB] to be opened initially. The [`TABVIEW`] is nested within a [`SPLITVIEW`] that uses a [`TREEVIEW`] for navigation. 
<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/TABVIEW-figa.png)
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