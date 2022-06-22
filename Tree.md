## Overview

The [`TREE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget creates a nested list of clickable [NODE] widgets. 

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
- To house a list of nodes for user navigation.

#### Ideals:
- As navigation aide for the user.
- As an informational display when simple nested titles are needed. 

#### Restrictions:
- If no navigation is needed, or the elements housed are a large number, consider using nested [`LIST`] widgets.
- [`TREE`], if given a widget inside of a node, will override all default attributes to null.
- Attributes on [`TREE`], like [`TABLE`], will cascade their values down each [`NODE`] in the [`TREE`] until overridden.



<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id  | String   | null   | The Id of the form used for databinding.  | . |
| Visible | bool  | true | If the widget is visible.| |
| expandedicon | String | null | The icon on each [`NODE`] if expanded == true.| |
| icon | String | null | The icon on each [`NODE`] if expanded == false. | |
| color | String | true | The color of each `icon` and `expandedicon`.| |




<br/>
<br/>
<br/>


## Examples
<br/>

```xml
<TREE icon="folder" expandedicon="folder_open" color="blue">
    <NODE label="System Maintenence">
        <NODE label="User Lists">
            <NODE label="User List Canada" icon="supervisor_account_outlined" expanded="false" onclick="open('USER01L-TREE?title=User List')"/>
            <NODE label="USER01L" icon="supervisor_account_outlined" expanded="false" onclick="open('user01l?title=User List')"/>
        </NODE>
    </NODE>
    <NODE label="Railcars" expanded="false">
        <NODE label="Railcar List" icon="open_in_new" expanded="false" onclick="open('GRID-RAIL-1-TREE?title=Rail List')"/>
    </NODE>
    <NODE label="East Chicago Management">
        <NODE label="Pre-loads" icon="open_in_new" expanded="false" onclick=""/>
    </NODE>		

    <NODE label="Truck list">
        <NODE label="Truck List" icon="open_in_new" expanded="false" onclick="open('truck11l?title=Truck List')"/>
    </NODE>				

    <NODE label="Tickets">
        <NODE label="Create a ticket" icon="open_in_new" expanded="false" onclick="open('TICK00A_SUPPORT?title=Create ticket')"/>
    </NODE>	
    <NODE label="Charts">
        <NODE label="Bar" icon="stacked_bar_chart" expanded="false" onclick="open('testchart-bar?title=Bar Chart')"/>
        <NODE label="Line" icon="stacked_line_chart" expanded="false" onclick="open('testchart-line?title=Line Chart')"/>
        <NODE label="Pie" icon="pie_chart" expanded="false" onclick="open('testchart-xpie?title=Pie Chart')"/>
        <NODE label="Combination" icon="waterfall_chart" expanded="false" onclick="open('testchart-combination?title=Combo Chart')"/>
    </NODE>	
    
</TREE>
```
###### (*fig. a*)
A [`TREEVIEW`] with nested [`NODE`] widgets. 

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