
## Overview

The [`BOX`](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/Container) widget returns a box to hold its children. By default, the container has no aesthetic, but can configured with a border, elevation, gradient, radius and more. If the [`BOX`](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/Container) widget is not given a constraint, it will grow as large as it can within its constraints.

<br/>



#### Table Of Contents

- [Overview](#overview)
		- [Table Of Contents](#table-of-contents)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Container Attributes](#container-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
				- [(*fig. b*)](#fig-b)
				- [(*img. b*)](#img-b)
				- [(*fig. c*)](#fig-c)
				- [(*img. c*)](#img-c)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
The container is a [`LAYOUT WIDGET`] used to hold multiple children, create visual separation between sections, or to provide invisible whitespace. 

#### Ideals:
- To hold children.
- To create aesthetic boundaries. 
- To provide whitespace between widgets.
- To allow overflow of children.

#### Restrictions:
- 
- 


<br/>
<br/>


## Container Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | String   | null   | The id of the widget used for databinding. |
| width           | Int / %    | null   | The width of the widget. |
| height          | Int / %    | null   | The height of the widget. |
| color           | List: Colors   | transparent    |   The Color of the widget, takes hex, RGB, and color names. If given multiple values, a gradient will be applied using the first two comma separated values.  |
| start*           | Alignment | null |   Start alignment of the gradient  |
| end*            | Alignment   | null |   End alignment of the gradient |
| opacity         | Double   | 0       |   The opacity of the widget and its children from 0.0-1.0.  |
| border | String | 'all'       |   Set sides of container to have a border, all, left, right, top, bottom  |
| bordercolor | Color   | transparent    |   The Color of the widget, takes hex, RGB, and color names.  |
| borderwidth | int | 0    |   The width of the border.  |
| radius**     | Double   | 0       |   The radius of the border edge, set to greater of width/height to create a full circle.  |
| opacity         | Double   | 0       |   The opacity of the widget from 0.0-1.0.  |
| blur | bool | false       |  If the widget blurs itself and its children or not.  |


###### *The order of start/end pairs can be swapped but you can't mix and match them. 
`[top/bottom, left/right, topleft/bottomright, topright/bottomleft]`

###### ** `radius` can only be used with `border='all' or border='none'`

<br/>
<br/>


## Examples
<br/>

```xml
<TEMPLATE>
<CARD width="300" height="300" color="blue">
	<CONTAINER   color="grey" width="" height="">
	<INPUT hint="testing"/>
	</CONTAINER> 
	</CARD>
</TEMPLATE>

```
###### (*fig. a*)
A [CONTAINER] will size to its child if given no constraints.   

<br/>
<br/>

![Map Example](https://github.com/BrayFlex/AppDaddy-Core-Public/blob/main/doc/img/CONTAINER-figa.PNG)
###### (*img. a*)


```xml
<TEMPLATE>
<CARD width="300" height="300" color="blue">
	<CONTAINER   color="grey" width="400" height="">
	<INPUT hint="testing"/>
	</CONTAINER> 
	</CARD>
</TEMPLATE>
```
###### (*fig. b*)

[CONTAINER] will overflow its parent when given a larger size, positioning its children within itself.

<br/>
<br/>

![Map Example](https://github.com/BrayFlex/AppDaddy-Core-Public/blob/main/doc/img/CONTAINER-figb.PNG)
###### (*img. b*)



```xml
<TEMPLATE>
<CARD width="300" height="300" color="blue">
	<CONTAINER   color="grey" width="50" height="">
	<INPUT hint="testing"/>
	</CONTAINER> 
	</CARD>
</TEMPLATE>
```
###### (*fig. c*)

[CONTAINER] with a smaller dimension than its child will resize its child if the child allows. 

<br/>
<br/>

![Map Example](https://github.com/BrayFlex/AppDaddy-Core-Public/blob/main/doc/img/CONTAINER-figc.PNG)
###### (*img. c*)

<br/>
<br/>
<br/>



### Other Widgets You May Find Useful:
- [Locations Widget](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/Locations-Widget)
- [Databroker Widget]()
- [Framework Widgets](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/Framework-Wrapped-Widgets)
<br/>
<br/>
<br/>