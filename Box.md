## Box :: [Decorated](./Decorated)

The  [`<BOX/>`](./Box) widget is a base class for other higher level widgets or can be used on its won to wrap other widgets. By default, the  [`<BOX/>`](./Box) has no styling similar to a `<div>` in html, but it can configured with a border, elevation, gradient, radius and more. The widget by default, lays its children out in a column configuration however this is configurable using the `layout=` attribute, see [layout attributes](#layout-attributes). 

#### Restrictions:
- An unbounded child widget [`ROW`](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/ROW) or [`COL`](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/COLUMN) will force `BOX` to grow in the unbounded direction, even if `expand="false"`.
- If the `BOX` widget is not given a size constraint it will grow as large as its parent, if not given a width and/or height and `expand="false"`, the widget will shrink to its largest child.

## Attributes :: [Decorated](./Decorated)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| expand          | bool   | true | If the widget expands to fill its parent, or shrinks to fit its children. |
| layout          | string | column  | Default layout inside the box. Valid options include row, column and stack |
| start           | string |         | starting position of the linear gradient |
| end             | string |         | ending position of the linear gradient |
| blur            | string |         | Default layout inside the box. Valid options include row, column and stack |
| border          | string | none    | Specifies borders on the box. Values include "none", "all", "top", "bottom", "left", "right" "vertical", and "horizontal"  |
| borderColor     | string |         | The Color of the widgets borders, takes hex, RGB, and color names. Can be a single value or a comma seperated list of up to 4 colors (top, right, bottom, left) |
| borderWidth     | double | 1       | The width of the widgets borders |
| radius          | double |         | The radius of the border corners, set to greater of width/height to create a full circle. Can be a single value or a comma seperated list of up to 4 values (Top Right, Bottom Right, Bottom Left, Top Left) |
| elevation       | string |         | Default layout inside the box. Valid options include row, column and stack |
| shadowColor     | string |         | Default layout inside the box. Valid options include row, column and stack |
| shadowX         | string |         | Default layout inside the box. Valid options include row, column and stack |
| shadowY         | string |         | Default layout inside the box. Valid options include row, column and stack |
| center          | string |         | Default layout inside the box. Valid options include row, column and stack |
| wrap            | string |         | Default layout inside the box. Valid options include row, column and stack |

## Properties :: [Decorated](./Decorated)
| Name            | Type   | Default | Description |
|-----------------|--------|---------|-------------|

## Events :: [Decorated](./Decorated)
| Name            | Default | Description |
|-----------------|---------|-------------|

## Methods :: [Decorated](./Decorated)
| Name            | Type   | Description |
|-----------------|--------|-------------|

## Examples

###### (*a basic box with a elevation*)
```xml
<FML align="center">
  <BOX color="lightblueaccent" width="50%" height="50%" center="true" radius="10" elevated="1">
    <TEXT bold="true" style="h3" color="blue" value="&lt;BOX /&gt;"/>
  </BOX>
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
- [Row](./Row)
- [Column](./Column)
- [Stack](./Stack)
