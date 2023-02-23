## Overview

The [`COLUMN/COL`](./Column) widget returns a column that lays its children out vertically. [`COL`](./Column), like [`ROW`](./Row), has specialized alignment properties on its main-axis and can be sized. When not given a height or width, the column will grow to its parents size in the Y direction, and shrink to its largest child in the X direction. 

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Alignment Attributes](#alignment-attributes)
- [Examples](#examples)
        - [(*a basic column with an alignment*)](#a-basic-column-with-an-alignment)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
A [`COL`](./Column) is best used to position multiple children in a vertical orientation for layout purposes.

#### Ideals:
- For vertical layout and spacing of widgets.
- To use valign your column must have a parent with a size that it can expand to.
- You can use the [`EXPAND`](./Expand) widget to allow non sized children to fill any remaining space in the column.

#### Restrictions:
- The specialized alignment properties will only work on the vertical axis, consider using a [`ROW`](./Row) for horizontal layouts.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id          | string     | null   | The id of the widget used for databinding |
| visible   | bool     | true   | Setting the widgets visibility |
| width      | int / %  | null | The width of the column, overrides expand |
| height       |  Int / % | match children  | The height of the row |
| center             | bool |  false | Centers on both axis |
| halign             | string | start | The horizontal alignment of the children. See [Alignment Attributes](#alignment-attributes) |
| valign             | string | start | The vertical alignment of the children. See [Alignment Attributes](#alignment-attributes) |
| expand        | bool | true | If true will size to parent on the vertical axis, if false shrink to children |
| shrink          | bool    | false | The reversed bool value of expand. This allows for a simple syntax to override the default of expand (true), instead of `expand=false` putting `shrink` will effectively do the same. |
| wrap        | bool | false | If the children grow past the width of the row it will wrap them below |

## Alignment Attributes
| Name            | Primary Attribute  | Description |
|-----------------|-------------|:--------|
| start              | halign, valign     | Aligns children at the start end of the axis. |
| end   | halign, valign | Aligns children at the end of the axis. |
| center      |halign, valign  | Aligns children in the center end of the axis. |
| between       | halign  |  Places the free space evenly between the children along the horizontal axis. |
| around       | halign   | Places the free space evenly between the children as well as half of that space before and after the first and last child along the horizontal axis.|
| evenly        | halign   | Places the free space evenly between the children as well as before and after the first and last child along the horizontal axis. |

> For in-depth alignment details see, [Layout Basics](./Layout-Basics)
## Examples

###### (*a basic column with an alignment*)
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

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/column-example1.xml&amp;title=Column&nbsp;Example1)

For in-depth examples and full applications, [visit fml.dev](https://fml.dev/)!

## Other Widgets You May Find Useful:
- [Layout Basics](./Layout-Basics)
- [BOX](./Box)
- [ROW](./Row)
- [STACK](./Stack)

