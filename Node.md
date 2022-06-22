## Overview

The [`NODE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget is a direct child of [`TREEVIEW`] or another [`NODE`]. A NODE can take any children, but some attributes will be overridden when given children that are not other [`NODE`] widgets.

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
- To define the NODES for [`TREE`] and their function.

#### Ideals:
- As a visual indicator and functional element of [`TREE`]. 

#### Restrictions:
- [`NODE`] can only be a child of other [`NODE`] widget or [`TREE`].
- [`NODE`], if it contains children besides another NODE, will set its icon and label to null and must be defined using [`TEXT`] and [`ICON`].
- If [`NODE`] in the above case inherits an icon, but contains children, the icon will remain but the label will be null.




<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id  | String   | null   | The Id of the form used for databinding.  | . |
| Visible | bool  | true | If the widget is visible.| |
| Label  | String   | null   | The label on the [`NODE`].  | . |
| Color | String/Hex  | black | The color of the icon.| |
| Icon | String  | null | The icon to be used when expanded == false.| |
| expandedicon | String  | null | The icon to be used when expanded == true.| |
| Expanded | bool  | false | The property to set to start in an expanded state.| |
| Onclick | String/Events  | null | The [EVENT]s to be executed onclick.| |




<br/>
<br/>
<br/>


## Examples
<br/>

```xml
<NODE label="Charts">
    <NODE label="Bar" icon="stacked_bar_chart" expanded="false" onclick="open('testchart-bar?title=Bar Chart')"/>
    <NODE label="Line" icon="stacked_line_chart" expanded="false" onclick="open('testchart-line?title=Line Chart')"/>
    <NODE label="Pie" icon="pie_chart" expanded="false" onclick="open('testchart-xpie?title=Pie Chart')"/>
    <NODE label="Combination" icon="waterfall_chart" expanded="false" onclick="open('testchart-combination?title=Combo Chart')"/>
</NODE>	
```
###### (*fig. a*)
A [`NODE`] with nested subnodes, and custom icons that override the example in [`TREE`]. 

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/TREEVIEW-figa.png)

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