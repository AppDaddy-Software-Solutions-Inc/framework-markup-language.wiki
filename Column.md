## Column :: [Box](./Box)

## Overview

The [`COLUMN/COL`](./Column) widget returns a column that lays its children out vertically. [`COL`](./Column), like [`ROW`](./Row), has specialized alignment properties on its main-axis and can be sized. When not given a height or width, the column will grow to its parents size in the Y direction, and shrink to its largest child in the X direction. 

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
  - [Inheritance](#inheritance)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes :: BOX](#attributes--box)
- [Examples](#examples)
        - [(*a basic column with an alignment*)](#a-basic-column-with-an-alignment)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

### Inheritance

Inherits from [BOX](./Box)

## Usage
A [`COL`](./Column) is best used to position multiple children in a vertical orientation for layout purposes.

#### Ideals:
- For vertical layout and spacing of widgets.
- To use valign your column must have a parent with a size that it can expand to.
- You can use the [`EXPAND`](./Expand) widget to allow non sized children to fill any remaining space in the column.

#### Restrictions:
- The specialized alignment properties will only work on the vertical axis, consider using a [`ROW`](./Row) for horizontal layouts.

## Attributes :: [BOX](./Box)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| layout          | static | column| Children are arranged vertically |
| expand          | bool   | true    | If the widget expands to fill its parent in the vertical axis, or shrink to fit its children. |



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

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/column-example1.xml)

For in-depth examples and full applications, [visit fml.dev](https://fml.dev/)!

## Other Widgets You May Find Useful:
- [Layout Basics](./Layout-Basics)
- [BOX](./Box)
- [ROW](./Row)
- [STACK](./Stack)

