## Overview

The [`CELL`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget is the container for displaying data within [`TABLE`]. It is a direct child of [`DATACOLUMN`] and can house any number of widgets.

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
- To define what is in each cell displayed to the user.

#### Ideals:
- As the parent widget to data housed within a TABLE.


#### Restrictions:
- [`CELL`] will act as a prototype for each row of data within the [`DATACOLUMN`].
- [`CELL`] lays its children out in a [`ROW`]


<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id  | String   | null   | The Id of the form used for databinding.  | . |
| selectedcolor | color/hex  | null  | The color of a cell when it is selected.| |
| selectedbordercolor | color/hex  | green  | The color of a cells border when it is selected.| |
| Color | bool  | null  | The color of the cell.| |
| Bordercolor | bool  | false  | The color of the cells border.| |
| Borderwidth | bool  | false  | The width of the cells border.| |


<br/>
<br/>


<br/>
<br/>


## Examples
<br/>

```xml

<DATACOLUMN  width="700" sort="railcar_name">
			<HEADER halign="center" valign="end">Railcar Name</HEADER>
			<CELL selectedcolor="#FFFF66" >
				<ROW>
					<TOOLTIP text="edit railcar">
						<LINK url="EDIT-RAILCAR?railcar_key={railcar_key}">
							<PADDING right="10">
								<ICON color="grey" icon="edit" size="18"/>
							</PADDING>
						</LINK>
					</TOOLTIP>
					<TEXT label="{railcar_name}"/>
				</ROW>
			</CELL>
		</DATACOLUMN>

```
###### (*fig. a*)
A [`CELL`] with an [`ICON`], a [`selectedcolor`] and other children.   

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/CELL-figa.png)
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