## Decorated :: [Viewable](./Viewable)

## Attributes :: [Inherited](./Inherited)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| color           | color  |         | The color of the widget, takes hex, RGB, and color names. Can be a single value or a comma seperated list of upto 4 colors  | 
| opacity         | double | 1       | The opacity of the widget and its children from 0.0 (invisible) - 1.0 (normal)  |

## Properties :: [Inherited](./Inherited)
| Name            | Values | Default | Description |
|-----------------|--------|---------|-------------|
|                 |        |         |             |

## Events :: [Inherited](./Inherited)
| Name            | Description |
|-----------------|-------------|
|                 |             | 

## Methods :: [Inherited](./Inherited)
| Name            | Type   | Description |
|-----------------|--------|-------------|
|                 |        |             |

    _colors = Xml.get(node: xml, tag: 'color');
    opacity = Xml.get(node: xml, tag: 'opacity');

## Attributes (alignment)
| Name            | Primary Attribute  | Description |
|-----------------|-------------|:--------|
| start           | halign, valign     | Aligns children at the start end of the axis. |
| end             | halign, valign | Aligns children at the end of the axis. |
| center          | halign, valign  | Aligns children in the center end of the axis. |

## Attributes (spacing)
| Name            | Primary Attribute  | Description |
|-----------------|-------------|:--------|
| between         | halign  |  Places the free space evenly between the children along the horizontal axis. |
| around          | halign   | Places the free space evenly between the children as well as half of that space before and after the first and last child along the horizontal axis.|
| evenly        | halign   | Places the free space evenly between the children as well as before and after the first and last child along the horizontal axis. |

## Attributes (decoration)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| color           | List: Colors   | transparent    |   The Color of the widget, takes hex, RGB, and color names. If given multiple values, a gradient will be applied using the first two comma separated values.  |
| start*           | Alignment | null |   Start alignment of the gradient. Must be the opposing value to end from the following pairs: 'top'/'bottom', 'left'/'right', 'topleft'/'bottomright', 'topright'/'bottomleft'.  |
| end*            | Alignment   | null |   End alignment of the gradient. Must be the opposing value to start from the following pairs: 'top'/'bottom', 'left'/'right', 'topleft'/'bottomright', 'topright'/'bottomleft'. |
| opacity         | double   | 0       |   The opacity of the widget and its children from 0.0-1.0.  |
| border | string | 'all'  |   Set sides of box to have a border, all, left, right, top, bottom & none  |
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


For in-depth examples and full applications, [visit fml.dev](https://fml.dev/)!

## Other Widgets You May Find Useful:
- [Layout Basics](./Layout-Basics)
- [BOX](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Box)
- [ROW](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row)
- [COLUMN](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Column)
- [STACK](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Stack)
