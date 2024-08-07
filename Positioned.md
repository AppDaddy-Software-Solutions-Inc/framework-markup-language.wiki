## Positioned

Positions widgets a distance from the edge(s) of a `STACK` or offset from the center, can also be used to dictate a `depth` depth to manually describe the order of layers within the parent `STACK`.  

#### Restrictions:
- Can only occur as a direct child of [`<STACK/>`](./Stack). Ignored otherwise.

### Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| top             | int    | null    | The number of pixels from the top of the `STACK` |
| left            | int    | null    | The number of pixels from the left of the `STACK` |
| right           | int    | null    | The number of pixels from the right of the `STACK` |
| bottom          | int    | null    | The number of pixels from the bottom of the `STACK` |
| xoffset         | int    | null    | The amount of offset on the x axis from the center of the `STACK` |
| yoffset         | int    | null    | The amount of offset on the y axis from the center of the `STACK` |
| depth           | int    | null    | Override the render order of the widget in the stack. |
| draggable       | bool   | false   | Unlike drag/drop, whene draggable is specified on the `POSITION` widget, the widget become draggable. To access the coordinates and size , refer to bindables `viewx`, `viewy`, `viewwidth` and `viewheight` |

> a `depth="2"` will render before a `depth="3"` regardless of the order in the template effectively layering the widget with `depth="3"` overtop.

