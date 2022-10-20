## Overview

The [`SPLITVIEW`](./Splitview) widget divides the horizontal space vertically into 2 views. The vertical divider can be moved along the horizontal axis to grow/shrink each view respectively which is particularity useful on large landscape displays. Its immediate children are [`VIEW`s](#view) which can contain user customizable dashboards, especially combined with [`TREEVIEW`](./Treeview) and [`TABVIEW`](./Tabview) as shown [here](#splitview-containing-a-treeview-and-a-tabview).

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
				- [(*Splitview containing a Treeview and a Tabview*)](#splitview-containing-a-treeview-and-a-tabview)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
Splitview serves as a powerful layout tool, (given enough horizontal space exists) allows users to adjust the size of and access two views side by side. In the [Examples](#examples) below you will see just some of ways to utilize this, the most powerful of which is combining a [`TREEVIEW`] and a [`TABVIEW`] as there is a lot of built in convenience to allow them to function and interact together without any special configuration.

#### Ideals:
- When a user could utilize two related views and they benefit from having control over the size ratio between them

#### Restrictions:
- `SPLITVIEW` only supports two `VIEWS`.
- `VIEWS` in `SPLITVIEW` will always be resizable based on ratio of one to the other. 
- To designate each of the two views, we must use <`VIEW`> as a direct child of `SPLITVIEW`.
- If using a `TABVIEW` in one of the views, `open()` events, regardless of the scope they are called in will open a new tab rather than a new page.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id  | String   | null   | The id used for databinding | |
| ratio | String  | 0.5 | the ratio of the first window to the second on load, 0.5 represents a 50% share of the left view, meaning our right view has a 50% share as well | |
| visible | bool  | true | If the widget is visible.| |

## Examples

![Splitview scrollto() Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/splitview-scrollto.gif)
<details><summary>Show Template</summary>

```xml
<CONTAINER width="500" height="500">
	<SPLITVIEW direction="horizontal" width="230" ratio=".18">
		<VIEW>
			<SCROLLER>
				<COLUMN>
					<CONTAINER id="red" color="red,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Red"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="redaccent" color="redaccent,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Red Accent"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="pink" color="pink,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Pink"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="pinkaccent" color="pinkaccent,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Pink Accent"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="purple" color="purple,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Purple"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="purpleaccent" color="purpleaccent,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Purple Accent"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="deeppurple" color="deeppurple,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Deep Purple"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="deeppurpleaccent" color="deeppurpleaccent,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Deep Purple Accent"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="indigo" color="indigo,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Indigo"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="indigoaccent" color="indigoaccent,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Indigo Accent"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="blue" color="blue,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Blue"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="blueaccent" color="blueaccent,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Blue Accent"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="lightblue" color="lightblue,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Light Blue"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="lightblueaccent" color="lightblueaccent,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Light Blue Accent"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="cyan" color="cyan,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Cyan"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="cyanaccent" color="cyanaccent,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Cyan Accent"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="teal" color="teal,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Teal"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="tealaccent" color="tealaccent,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Teal Accent"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="green" color="green,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Green"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="greenaccent" color="greenaccent,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Green Accent"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="lightgreen" color="lightgreen,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Light Green"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="lightgreenaccent" color="lightgreenaccent,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Light Green Accent"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="lime" color="lime,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Lime"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="limeaccent" color="limeaccent,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Lime Accent"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="yellow" color="yellow,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Yellow"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="yellowaccent" color="yellowaccent,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Yellow Accent"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="amber" color="amber,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Amber"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="amberaccent" color="amberaccent,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Amber Accent"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="orange" color="orange,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Orange"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="orangeaccent" color="orangeaccent,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Orange Accent"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="deeporange" color="deeporange,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Deep Orange"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="deeporangeaccent" color="deeporangeaccent,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Deep Orange Accent"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="brown" color="brown,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Brown"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="black" color="black,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Black"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="grey" color="grey,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="Grey"/>
						</CENTER>
					</CONTAINER>
					<CONTAINER id="white" color="white,blur" start="left" end="right" width="100%" height="20%">
						<CENTER>
							<TEXT value="White"/>
						</CENTER>
					</CONTAINER>
				</COLUMN>
			</SCROLLER>
		</VIEW>

		<VIEW>
			<BOX expand="true" height="90%" color="#F8FBFC">
				<TREE icon="keyboard_arrow_right" expandedicon="keyboard_arrow_down">
					<NODE label="Scroll To Event" expanded="true">
						<NODE label="Red" onclick="scrollto('red')" />
						<NODE label="Purple" onclick="scrollto('pink')" />
						<NODE label="Purple" onclick="scrollto('purple')" />
						<NODE label="Purple" onclick="scrollto('indigo')" />
						<NODE label="Blue" onclick="scrollto('blue')" />
						<NODE label="Green" onclick="scrollto('teal')" />
						<NODE label="Green" onclick="scrollto('green')" />
						<NODE label="Yellow" onclick="scrollto('yellow')" />
						<NODE label="Yellow" onclick="scrollto('orange')" />
						<NODE label="Yellow" onclick="scrollto('grey')" />
					</NODE>
				</TREE>
			</BOX>
			<BOX height="10%" color="#313131">
				<CENTER>
					<TEXT color="white" label="Side Menu Example" />
				</CENTER>
			</BOX>
		</VIEW>
	</SPLITVIEW>
</CONTAINER>
```

</details>

###### (*Splitview containing a Treeview and a Tabview*)
![Splitview Treeview/Tabview Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/splitview-tabview.png)

### Other Widgets You May Find Useful:
- [`TREEVIEW`](./Treeview)
- [`TABVIEW`](./Tabview)
- [Databrokers](./Databrokers)

