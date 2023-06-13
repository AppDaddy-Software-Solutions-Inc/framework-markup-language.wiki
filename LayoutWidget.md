## Attributes :: [VisibleWidget](./VisibleWidget) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| width           | int / %    | | The width of the widget. |
| height          | int / %    | | The height of the widget. |
| maxwidth           | int / %   | Infinity | The maximum width of the widget. Used when width/height is a % or null.|
| maxheight          | int / %  |  Infinity | The maximum height of the widget. Used when width/height is a % or null. |
| minwidth           | int / %   | 0 | The minimum width of the widget. Used when width/height is a % or null. |
| minheight          | int / %   | 0 | The minimum height of the widget. Used when width/height is a % or null. |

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

For in-depth examples and full applications, [visit fml.dev](https://fml.dev/)!

## Other Widgets You May Find Useful:
- [Layout Basics](./Layout-Basics)
- [ROW](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/ROW)
- [COLUMN](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/COLUMN)
- [STACK](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/STACK)
