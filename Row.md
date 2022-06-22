## Overview

The [`ROW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row) widget returns a row with infinite width in the x direction. [`ROW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row), like [`COLUMN`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Column) has specialized alignment properties on its main-axis and can be sized.

<br/>



#### Table Of Contents

- [Row Attributes](#rowattributes)
- [Secondary Attributes](#secondaryattributes)
- [Usage](#Usage)
  - [Ideals](#ideals)
  - [Restrictions](#restrictions)
- [Examples](#examples) 
  - [fig. a](#figa) 
  - [img. a](#imga) 


<br/>


## Usage
A [`ROW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) is best used to position multiple children in a horizontal orientation for layout purposes. 

#### Ideals:
- For horizontal layout and spacing of widgets.

#### Restrictions:
- The specialized alignment properties will only work on the horizontal axis, consider using a [`COLUMN`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Column) for horizontal layouts.

<br/>
<br/>


## Row Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id          | String     | null   | The id of the widget used for databinding. |
| visible   | Bool     | true   | Setting the widgets visibility. |
| width      | Int / %  | false   | The width of the widget. |
| height       |  Int / % | true   |  The height of the widget. |
| center             | Bool |  false | The widgets children will be centered. `halign` and `valign` override this in their respective directions. |
| halign             | String | start | The horizontal alignment of the children. In all cases this can be 'start', 'top', 'end', 'bottom', 'center'. |
| valign             | String | start | The vertical alignment of the children. In all cases this can be 'start', 'top', 'end', 'bottom', 'center'. |
| shrinkwrap        | bool   | false | If true will size to children instead of parent |
| wrap        | bool   | false | If true will size to children instead of parent |


## Secondary Attributes
| Name            | Primary Attribute  | Description |
|-----------------|-------------|:--------:|
| start              | halign, valign     | Aligns children at the start end of the axis. |
| end   | halign, valign | Aligns children at the end of the axis. |
| center      |halign, valign  | Aligns children in the center end of the axis. |
| between       | halign  |  Places the free space evenly between the children along the horizontal axis. |
| around       | halign   | Places the free space evenly between the children as well as half of that space before and after the first and last child along the horizontal axis.|
| evenly        | halign   | Places the free space evenly between the children as well as before and after the first and last child along the horizontal axis. |



<br/>
<br/>


## Examples
<br/>

For further explanation see, [Layout Basics](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Layout-Basics)

```xml

<TEMPLATE>
	<CARD  color="grey" width="500" height="500">
		<COLUMN valign="evenly">
			<ROW halign="start">
				<TEXT label="start" weight="bold"/>
				<ICON icon="lens" color="red"/>
				<ICON icon="lens" color="red"/>
				<ICON icon="lens" color="red"/>
				<ICON icon="lens" color="red"/>
			</ROW>
			<ROW halign="end">
				<TEXT label="end" weight="bold"/>
				<ICON icon="lens" color="red"/>
				<ICON icon="lens" color="red"/>
				<ICON icon="lens" color="red"/>
				<ICON icon="lens" color="red"/>
			</ROW>
			<ROW halign="center">
				<TEXT label="center" weight="bold"/>
				<ICON icon="lens" color="red"/>
				<ICON icon="lens" color="red"/>
				<ICON icon="lens" color="red"/>
				<ICON icon="lens" color="red"/>
			</ROW>
			<ROW halign="between">
				<TEXT label="between" weight="bold"/>
				<ICON icon="lens" color="red"/>
				<ICON icon="lens" color="red"/>
				<ICON icon="lens" color="red"/>
				<ICON icon="lens" color="red"/>
			</ROW>
			<ROW halign="around">
				<TEXT label="around" weight="bold"/>
				<ICON icon="lens" color="red"/>
				<ICON icon="lens" color="red"/>
				<ICON icon="lens" color="red"/>
				<ICON icon="lens" color="red"/>
			</ROW>
			<ROW halign="evenly">
				<TEXT label="evenly" weight="bold"/>
				<ICON icon="lens" color="red"/>
				<ICON icon="lens" color="red"/>
				<ICON icon="lens" color="red"/>
				<ICON icon="lens" color="red"/>
			</ROW>
		</COLUMN>
	</CARD> 
</TEMPLATE>

```
###### (*fig. a*)
 


![Column Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/ROW-figa.png)
###### (*img. a*)



<br/>
<br/>
<br/>



### Other Widgets You May Find Useful:
- [Layout Basics](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Layout-Basics)
- [Column Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Column)
<br/>
<br/>
<br/>
