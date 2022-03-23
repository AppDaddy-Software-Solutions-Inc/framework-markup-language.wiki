## Overview

The `COLUMN/COL` widget returns a column that lays its children out vertically. `COL`, like [`ROW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row), has specialized alignment properties on its main-axis and can be sized. When not given a height or width, the column will grow to its parents size in the Y direction, and shrink to its largest child in the X direction. 

<br/>



#### Table Of Contents

- [Attributes](#columnattributes)
- [Secondary Attributes](#secondaryattributes)
- [Usage](#Usage)
  - [Ideals](#ideals)
  - [Restrictions](#restrictions)
- [Examples](#examples) 
  - [fig. a](#figa) 
  - [img. a](#imga) 


<br/>


## Usage
A [`COLUMN`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Column) is best used to position multiple children in a vertical orientation for layout purposes.

#### Ideals:
- For vertical layout and spacing of widgets.
- To use valign your column must have a parent with a size that it can expand to.

#### Restrictions:
- The specialized alignment properties will only work on the vertical axis, consider using a [`ROW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row) for horizontal layouts.

<br/>
<br/>

## Data Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id          | String     | null   | The id of the widget used for databinding. |

## Layout Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| visible   | Bool     | true   | Setting the widgets visibility. |
| width      | Int / %  | false   | The width of the widget. |
| height       |  Int / % | true   |  The height of the widget. |
| center             | Bool |  false | The widgets children will be centered. `halign` and `valign` override this in their respective directions. |
| halign             | String | start | The horizontal alignment of the children. In all cases this can be 'start', 'top', 'end', 'bottom', 'center'. |
| valign             | String | start | The vertical alignment of the children. In all cases this can be 'start', 'top', 'end', 'bottom', 'center'. |
| expand      | bool   | true | If false will size to children instead of parent in the main axis direction. |
| wrap        | bool   | false | If the parent will allow its children to wrap rather than overflow. |
| pad   | String Ints | 0 | Inner padding between the edge of the box and its children. Can be ints representing `all`, `horizontal, vertical` or `t,r,l,b`. |


## Secondary Attributes
| Name            | Primary Attribute  | Description |
|-----------------|-------------|----------|
| start              | halign, valign     | Aligns children at the start end of the axis. |
| end   | halign, valign | Aligns children at the end of the axis. |
| center      |halign, valign  | Aligns children in the center end of the axis. |
| between       | valign  |  Places the free space evenly between the children along the vertical axis. |
| around       | valign   | Places the free space evenly between the children as well as half of that space before and after the first and last child along the vertical axis.|
| evenly        | valign   | Places the free space evenly between the children as well as before and after the first and last child along the vertical axis. |



<br/>
<br/>


## Examples
<br/>

```xml
<FML>
    <COL valign="between">
       <TEXT value="Hello World!"/>
       <TEXT value="Hello World!"/>
       <TEXT value="Hello World!"/>
       <TEXT value="Hello World!"/>
    </COL>
</FML>
```
###### (*a basic column with an alignment*)

<br/>

For in-depth examples and full applications, [visit fml.dev](https://fml.dev/)!

<br/>
<br/>



### Other Widgets You May Find Useful:
- [BOX](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Box)
- [ROW](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row)
- [STACK](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Stack)
<br/>
<br/>
<br/>
