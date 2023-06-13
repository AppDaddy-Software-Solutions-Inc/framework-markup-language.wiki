## Row :: [LayoutWidget](./LayoutWidget)

Inherits from [LayoutWidget](./LayoutWidget)

## Overview

The [`ROW`](./Row) widget returns a row with expanding width in the x direction. [`ROW`](./Row) and [`COLUMN`](./Column) both have specialized alignment properties along their respective main-axis.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes :: VisibleWidget (inherited attributes)](#attributes--visiblewidget-inherited-attributes)
- [Alignment Attributes](#alignment-attributes)
- [Examples](#examples)
  - [Row example](#row-example)
  - [Row with `wrap="true"`](#row-with-wraptrue)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
A [`ROW`](./Row) is best used to position multiple children in a horizontal orientation for layout purposes. 

#### Ideals:
- For horizontal layout and alignment/spacing of widgets.

#### Restrictions:
- The specialized alignment properties will only work on the horizontal axis, consider using a [`COLUMN`](./Column) for vertical layouts.

## Attributes (Inherited) :: [LayoutWidget](./LayoutWidget)

## Attributes (layout)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| wrap        | bool | false | If the children grow past the width of the row it will wrap them below |

> For in-depth alignment details see, [Layout Basics](./Layout-Basics)
## Examples

### Row example
```xml
<FML>
    <BOX layout="column" width="100%" color="#EEEEEE">
        <ROW halign="between" valign="center">
            <BUTTON onclick="back()" label="Go Back" color="black">
                <ICON icon="keyboard_arrow_left" />
            </BUTTON>
            <TEXT label="Page Title" size="24" />
            <ROW expand="false" valign="center">
                <INPUT width="100" hint="Search" />
                <ICON icon="search" />
            </ROW>
        </ROW>
    </BOX>
</FML>
```
![Row](https://fml.dev/images/docs/row.png)

### Row with `wrap="true"`

*When `wrap="true"` the row tries to put as much as it can in the row then creates wraps below doing the same, only the last wrap will follow alignment, the rest will just align to the start of the main axis*

```xml
<FML>
    <BOX expand="false" width="100%" maxwidth="500" color="bluegrey">
        <ROW halign="evenly" wrap="true">
            <BOX width="100" height="28" color="amber" center="true">
                <TEXT>Hey Hi Hello</TEXT>    
            </BOX>
            <ICON icon="waving_hand" color="orange" />
            <BOX width="100" height="28" color="amber" center="true">
                <TEXT>Hey Hi Hello</TEXT>    
            </BOX>
            <ICON icon="waving_hand" color="orange" />
            <BOX width="100" height="28" color="amber" center="true">
                <TEXT>Hey Hi Hello</TEXT>    
            </BOX>
            <ICON icon="waving_hand" color="orange" />
            <BOX width="100" height="28" color="amber" center="true">
                <TEXT>Hey Hi Hello</TEXT>    
            </BOX>
            <ICON icon="waving_hand" color="orange" />
            <BOX width="100" height="28" color="amber" center="true">
                <TEXT>Hey Hi Hello</TEXT>    
            </BOX>
            <ICON icon="waving_hand" color="orange" />
            <BOX width="100" height="28" color="amber" center="true">
                <TEXT>Hey Hi Hello</TEXT>    
            </BOX>
            <ICON icon="waving_hand" color="orange" />
            <BOX width="100" height="28" color="amber" center="true">
                <TEXT>Hey Hi Hello</TEXT>    
            </BOX>
            <ICON icon="waving_hand" color="orange" />
        </ROW>
    </BOX>
</FML>
```
![Row](https://fml.dev/images/docs/row.gif)
<!-- ![Wrapping Row](https://fml.dev/images/docs/row-wrap.png) -->


![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/row-example1.xml)

## Other Widgets You May Find Useful:
- [Layout Basics](./Layout-Basics)
- [`BOX`](./Box)
- [`COLUMN`](./Column)
- [`STACK`](./Stack)

