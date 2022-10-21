## Overview

The [`ROW`](./Row) widget returns a row with expanding width in the x direction. [`ROW`](./Row) and [`COLUMN`](./Column) both have specialized alignment properties along their respective main-axis.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Row Attributes](#row-attributes)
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

## Row Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id          | String     | null   | The id of the widget used for databinding. |
| visible   | Bool     | true   | Setting the widgets visibility. |
| width      | Int / %  | 100%   | The width of the widget. |
| height       |  Int / % | shrinks to children  |  The height of the widget. |
| center             | Bool |  false | The widgets children will be centered. `halign` and `valign` override this in their respective directions. |
| halign             | String | start | The horizontal alignment of the children. See [Alignment Attributes](#alignment-attributes) |
| valign             | String | start | The vertical alignment of the children. See [Alignment Attributes](#alignment-attributes) |
| expand        | bool   | true | If true will size to parent on the horizontal axis |
| wrap        | bool   | false | If the children grow past the width of the row it will wrap them below |

## Alignment Attributes
| Name            | Primary Attribute  | Description |
|-----------------|-------------|:--------:|
| start              | halign, valign     | Aligns children at the start end of the axis. |
| end   | halign, valign | Aligns children at the end of the axis. |
| center      |halign, valign  | Aligns children in the center end of the axis. |
| between       | halign  |  Places the free space evenly between the children along the horizontal axis. |
| around       | halign   | Places the free space evenly between the children as well as half of that space before and after the first and last child along the horizontal axis.|
| evenly        | halign   | Places the free space evenly between the children as well as before and after the first and last child along the horizontal axis. |

> For in-depth alignment details see, [Layout Basics](./Layout-Basics)
## Examples

### Row example
```xml
<T>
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
</T>
```
![Row](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/row.png)

### Row with `wrap="true"`

*When `wrap="true"` the row tries to put as much as it can in the row then creates wraps below doing the same, only the last wrap will follow alignment, the rest will just align to the start of the main axis*

```xml
<T>
    <BOX layout="column" height="100" width="500" color="bluegrey">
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
</T>
```
![Wrapping Row](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/row-wrap.png)

## Other Widgets You May Find Useful:
- [Layout Basics](./Layout-Basics)
- [`COLUMN`](./Column)

