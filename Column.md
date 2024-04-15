## COLUMN :: [BOX](./BOX)

The [`<COLUMN/>`](./COLUMN) or [`<COL/>`](./COLUMN) widget lays out its children vertically. [`<COL/>`](./Column), like [`<ROW/>`](./Row), has specialized alignment properties on its main-axis and can be sized. When not given a height and/or width, the column will grow to its parents size in the Y direction, and shrink to its largest child in the X direction. 

#### Restrictions:
- The specialized alignment properties will only work on the vertical axis, consider using a [`ROW`](./Row) for horizontal layouts.

## Attributes :: [Box](./Box)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| expand          | bool   | true    | If the widget expands to fill its parent, or shrinks to fit its children. By default, the COLUMN widget expands vertically to fill the available space and shrinks horizontally to the width of its largest child |
| layout          | string | column  | Fixed override on Box. Cannot be changed |

## Properties :: [Box](./Box)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|

## Events :: [Box](./Box)
| Name            | Default | Description |
|-----------------|---------|-------------|

## Methods :: [Box](./Box)
| Name            | Type   | Description |
|-----------------|--------|-------------|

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
- The [BOX](./BOX) widget
- The [ROW](./ROW) widget
- The [STACK](./STACK) widget
