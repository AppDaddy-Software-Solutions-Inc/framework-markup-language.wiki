
## Overview

The `BOX` widget is the most common widget used. By default, the `BOX` has no styling similar to a `<div>` in html, but it can configured with a border, elevation, gradient, radius and more. The widget by default, lays its children out in a column configuration however this is configurable using the `layout=` attribute, see [layout attributes](#layout-attributes). 

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Data Attributes](#data-attributes)
- [Layout Attributes](#layout-attributes)
- [Decoration Attributes](#decoration-attributes)
				- [** `radius` can only be used with `border='all'` or `border='none'`](#-radius-can-only-be-used-with-borderall-or-bordernone)
- [Examples](#examples)
				- [(*a basic box with a elevation*)](#a-basic-box-with-a-elevation)
				- [(*a dynamically sized box with children in a wrapping row*)](#a-dynamically-sized-box-with-children-in-a-wrapping-row)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

- [Examples](#examples)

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

## Attributes :: [VisibleWidget](./VisibleWidget) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | string   | null   | The id of the widget used for [Databinding](./Databinding-Basics). |

## Layout Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| visible          | bool | true | If the widget is visible on the screen. |
| layout           | string | column | The layout of the children. Can be 'col', 'column', 'stack', 'row'. |
| expand          | bool    | true | If the widget expands to fill its parent, or shrinks to fit its children. |
| shrink          | bool    | false | The reversed bool value of expand. This allows for a simple syntax to override the default of expand (true), instead of `expand=false` putting `shrink` will effectively do the same. |
| width           | int / %    | null   | The width of the widget. |
| height          | int / %    | null   | The height of the widget. |
| maxwidth           | int    | Infinity | The maximum width of the widget. Used when width/height is a % or null.|
| maxheight          | int   |  Infinity | The maximum height of the widget. Used when width/height is a % or null. |
| minwidth           | int    | 0 | The minimum width of the widget. Used when width/height is a % or null. |
| minheight          | int    | 0 | The minimum height of the widget. Used when width/height is a % or null. |
| center             | bool |  false | The widgets children will be centered. `halign` and `valign` override this in their respective directions. |
| halign             | string | start | The horizontal alignment of the children. In all cases this can be 'start', 'top', 'end', 'bottom', 'center'. |
| valign             | string | start | The vertical alignment of the children. In all cases this can be 'start', 'top', 'end', 'bottom', 'center'. |
| wrap               | bool| false | If the children will wrap in the main axis direction instead of overflow when laid out in a row or column. |
| padd   | string Ints | 0 | Inner padding between the edge of the box and its children. Can be ints representing `all`, `horizontal, vertical` or `t,r,l,b`. |

## Decoration Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| border | string | 'all'  |   Set sides of container to have a border, all, left, right, top, bottom, none.  |
| color           | List: Colors   | transparent    |   The Color of the widget, takes hex, RGB, and color names. If given multiple values, a gradient will be applied using the first two comma separated values.  |
| start*           | Alignment | null |   Start alignment of the gradient. Must be the opposing value to end from the following pairs: 'top'/'bottom', 'left'/'right', 'topleft'/'bottomright', 'topright'/'bottomleft'.  |
| end*            | Alignment   | null |   End alignment of the gradient. Must be the opposing value to start from the following pairs: 'top'/'bottom', 'left'/'right', 'topleft'/'bottomright', 'topright'/'bottomleft'. |
| opacity         | double   | 0       |   The opacity of the widget and its children from 0.0-1.0.  |
| border | string | 'all'  |   Set sides of container to have a border, all, left, right, top, bottom  |
| bordercolor | Color   | transparent    |   The Color of the widget, takes hex, RGB, and color names.  |
| borderwidth | int | 2 |   The width of the border in logical pixels.  |
| radius**     | List | 0       |   The radius of the border edge, set to greater of width/height to create a full circle. If comma seperated, the radius will be TR, BR, BL, TL |
| opacity         | double   | 0       |   The opacity of the widget from 0.0-1.0.  |
| blur | bool | false       |  The widget will blur itself and its children.  |
| elevation | int | 0 |   The elevation of the widget. when set, the shadow will be offset from the original size and position  |
| shadowx | Color   | 4    |   The x offset of the shadow with 0 being center. Negatives will move the shadow right.   |
| shadowy | Color   | -4 |   The y offset of the shadow with 0 being center. Negatives will move the shadow left.   |
| shadowcolor | Color   | grey |   The Color of the widgets shadow, takes hex, RGB, and color names.  |

###### ** `radius` can only be used with `border='all'` or `border='none'`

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
![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/box-example1.xml&amp;title=Box&nbsp;Example1)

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
![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/box-example2.xml&amp;title=Box&nbsp;Example2)

For in-depth examples and full applications, [visit fml.dev](https://fml.dev/)!

## Other Widgets You May Find Useful:
- [Layout Basics](./Layout-Basics)
- [ROW](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/ROW)
- [COLUMN](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/COLUMN)
- [STACK](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/STACK)
