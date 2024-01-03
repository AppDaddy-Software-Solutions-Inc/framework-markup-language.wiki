## Box :: [DecoratedWidget](./DecoratedWidget)

## Overview

The `BOX` widget is a base class for other higher level widgets or can be used on its won to wrap other widgets. By default, the `BOX` has no styling similar to a `<div>` in html, but it can configured with a border, elevation, gradient, radius and more. The widget by default, lays its children out in a column configuration however this is configurable using the `layout=` attribute, see [layout attributes](#layout-attributes). 

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
  - [Inheritance](#inheritance)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes (layout) :: LayoutWidget](#attributes-layout--layoutwidget)
- [Attributes (decoration)](#attributes-decoration)
        - [\*\* `radius` can only be used with `border='all'` or `border='none'`](#-radius-can-only-be-used-with-borderall-or-bordernone)
- [Examples](#examples)
        - [(*a basic box with a elevation*)](#a-basic-box-with-a-elevation)
        - [(*a dynamically sized box with children in a wrapping row*)](#a-dynamically-sized-box-with-children-in-a-wrapping-row)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

### Inheritance

Inherits from [DecoratedWidget](./DecoratedWidget)

## Usage
`BOX` is a wrapper used for UI stylization and layout, it holds one or more children. 

#### Ideals:
- Layout children.
- Facilitate aesthetic designs, boundaries and shapes. 
- Add a decorative wrapper.

#### Restrictions:
- An unbounded child widget [`ROW`](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/ROW) or [`COL`](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/COLUMN) will force `BOX` to grow in the unbounded direction, even if `expand="false"`.
- If `layout="row"` or `layout="col"`, the [`EXPAND`](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/EXPAND) widget can be used as a child of `BOX`.
- If the `BOX` widget is not given a size constraint it will grow as large as its parent, if not given a width and/or height and `expand="false"`, the widget will shrink to its largest child.

## Attributes (layout) :: [DecoratedWidget](./DecoratedWidget)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| layout           | string | column | The layout of the children. Can be 'col', 'column', 'stack', 'row'. |
| expand          | bool    | true | If the widget expands to fill its parent, or shrinks to fit its children. |

## Examples

###### (*a basic box with a elevation*)
```xml
<FML>
    <CENTER>
        <BOX color="lightblueaccent" width="50%" height="50%" center="true" radius="10" elevated="1">
           <TEXT bold="true" style="h3" color="blue" value="&lt;BOX /&gt;"/>
        </BOX>
    </CENTER>
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/box-example1.xml&amp;title=Box&nbsp;Example1)

###### (*a dynamically sized box with children in a wrapping row*)
```xml
<FML>
    <SCROLLER>
        <BOX layout="row" wrap="true" expand="false" width="100%" maxwidth="500" color="bluegrey">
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
        </BOX>
    </SCROLLER>
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/box-example2.xml)

For in-depth examples and full applications, [visit fml.dev](https://fml.dev/)!

## Other Widgets You May Find Useful:
- [Layout Basics](./Layout-Basics)
- [ROW](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row)
- [COLUMN](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Column)
- [STACK](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Stack)
