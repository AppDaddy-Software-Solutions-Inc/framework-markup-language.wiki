## Name :: [Inherited](./Inherited)

## Overview

The `BOX` widget is a base class for other higher level widgets or can be used on its won to wrap other widgets. By default, the `BOX` has no styling similar to a `<div>` in html, but it can configured with a border, elevation, gradient, radius and more. The widget by default, lays its children out in a column configuration however this is configurable using the `layout=` attribute, see [layout attributes](#layout-attributes). 

#### Restrictions:
- An unbounded child widget [`ROW`](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/ROW) or [`COL`](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/COLUMN) will force `BOX` to grow in the unbounded direction, even if `expand="false"`.
- If `layout="row"` or `layout="col"`, the [`EXPAND`](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/EXPAND) widget can be used as a child of `BOX`.
- If the `BOX` widget is not given a size constraint it will grow as large as its parent, if not given a width and/or height and `expand="false"`, the widget will shrink to its largest child.

## Attributes :: [Inherited](./Inherited)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| layout          | string | column  | Deault layout inside the box. Valid options are row, column and stack |
| expand          | bool   | true | If the widget expands to fill its parent, or shrinks to fit its children. |

## Properties :: [Inherited](./Inherited)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| layout          | string | column  | Deault layout inside the box. Valid options are row, column and stack |
| expand          | bool   | true | If the widget expands to fill its parent, or shrinks to fit its children. |

## Methods :: [Inherited](./Inherited)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| layout          | string | column  | Deault layout inside the box. Valid options are row, column and stack |
| expand          | bool   | true | If the widget expands to fill its parent, or shrinks to fit its children. |

## Examples

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/box-example2.xml)

For in-depth examples and full applications, [visit fml.dev](https://fml.dev/)!

## Other Widgets You May Find Useful:
- [Layout Basics](./Layout-Basics)
- [Row](./Row)
- [Column](./Column)
- [Stack](./Stack)
