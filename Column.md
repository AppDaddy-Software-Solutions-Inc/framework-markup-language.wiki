## Overview

The [`COLUMN`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Column) widget returns a column that lays its children out vertically. [`COLUMN`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Column), like [`ROW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row), Column has specialized alignment properties on its main-axis and can be sized. When not given a height or width, the column will grow in the Y direction to its parents size, and shrink to its largest child in the X direction. 

<br/>



#### Table Of Contents

- [Column Attributes](#columnattributes)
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


## Column Attributes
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
| wrap        | bool   | false | If the parent will allow its children to wrap. |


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

For further explanation see, [Layout Basics](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Layout-Basics)

```xml

<CARD width="500" height="500" color="grey">
    <ROW halign="evenly">
        <COLUMN valign="start">
            <TEXT label="start" weight="bold"/>
            <ICON icon="lens" color="red"/>
            <ICON icon="lens" color="red"/>
            <ICON icon="lens" color="red"/>
            <ICON icon="lens" color="red"/>
        </COLUMN>
        <COLUMN valign="end">
            <TEXT label="end" weight="bold"/>
            <ICON icon="lens" color="red"/>
            <ICON icon="lens" color="red"/>
            <ICON icon="lens" color="red"/>
            <ICON icon="lens" color="red"/>
        </COLUMN>
        <COLUMN valign="center">
            <TEXT label="center" weight="bold"/>
            <ICON icon="lens" color="red"/>
            <ICON icon="lens" color="red"/>
            <ICON icon="lens" color="red"/>
            <ICON icon="lens" color="red"/>
        </COLUMN>
        <COLUMN valign="between">
            <TEXT label="between" weight="bold"/>
            <ICON icon="lens" color="red"/>
            <ICON icon="lens" color="red"/>
            <ICON icon="lens" color="red"/>
            <ICON icon="lens" color="red"/>
        </COLUMN>
        <COLUMN valign="around">
            <TEXT label="around" weight="bold"/>
            <ICON icon="lens" color="red"/>
            <ICON icon="lens" color="red"/>
            <ICON icon="lens" color="red"/>
            <ICON icon="lens" color="red"/>
        </COLUMN>
        <COLUMN valign="evenly">
            <TEXT label="evenly" weight="bold"/>
            <ICON icon="lens" color="red"/>
            <ICON icon="lens" color="red"/>
            <ICON icon="lens" color="red"/>
            <ICON icon="lens" color="red"/>
        </COLUMN>
    </ROW>
</CARD> 

```
###### (*fig. a*)
 


![Column Example](https://github.com/AppDaddy-Software-Solutions-Inc/CORE-Wiki/blob/master/doc/img/COLUMN-figa.png)
###### (*img. a*)



<br/>
<br/>
<br/>



### Other Widgets You May Find Useful:
- [Layout Basics](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Layout-Basics)
- [Row Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row)
<br/>
<br/>
<br/>
