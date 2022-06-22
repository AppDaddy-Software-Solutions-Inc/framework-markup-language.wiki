## Overview

The [`DATACOLUMN`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget is the parent for the [`CELL`]. [`DATACOLUMN`] takes a specialized child [`HEADER`](different from the [HEADER] widget), and [`CELL`] which defines the contents of each cell in the column of [`TABLE`]. 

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
- To define each column of cells displayed to the user.

#### Ideals:
- To set the width of the expected data and define its title and children.


#### Restrictions:
- [`HEADER`] can take any children and is a [`COLUMN`] by default.
- [`CELL`] and the specialized [`HEADER`] are the only direct children of [`DATACOLUMN`].


<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id  | String   | null   | The Id of the form used for databinding.  | . |
| width  | bool  | false  | The width of the DATACOLUMN.| |



<br/>
<br/>


<br/>
<br/>


## Examples
<br/>

```xml

<DATACOLUMN  width="700" sort="railcar_name">
			<HEADER halign="center" valign="end"><ICON icon="save"/></HEADER>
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
A [`DATACOLUMN`] with an [`CELL`] and a [`HEADER`] with an icon.   

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/DATACOLUMN-figa.png)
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