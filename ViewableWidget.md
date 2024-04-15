## ViewableWidget : [Widget](./Widget)

`ViewableWidget` is an inherited class and cannot be created directly in markup.

## Attributes
| Name            | Type   | Default  | Description | Req      |
|-----------------|--------|----------|-------------|----------|
| visible         | bool   | true     | Widget is visible or hidden | |
| enabled         | bool   | true     | Widget is enabled or disabled by default | |
| width           | int / %    | | The width of the widget expressed in pixels or as a percentage of its parent. |
| height          | int / %    | | The height of the widget expressed in pixels size or as a percentage of its parent. |
| maxwidth        | int / %    | Infinity | The maximum width of the widget. Used when width/height is a % or null.|
| maxheight       | int / %    | Infinity | The maximum height of the widget. Used when width/height is a % or null. |
| minwidth        | int / %    | 0 | The minimum width of the widget. Used when width/height is a % or null. |
| minheight       | int / %    | 0 | The minimum height of the widget. Used when width/height is a % or null. |
| valign          | string     | 0 | The widgets children vertical alignment. Values include "start, left, end, right, center, around, between, evenly" |
| halign          | string     | 0 | The widgets children horizontal alignment. Values include "start, left, end, right, center, around, between, evenly" |
| flex            | double     |   | If specfied, this widget is laid out after all of its other fixed width or fixed height siblings are rendered and is allowed to fill a space proportional to the flex factor. For example, a flex=2 would be allocated twice the remaining space as a sibling with flex=1 |
| flexfit         | string     | tight| Valid values are "loose" (child can be at most as large as the available space, but is allowed to be smaller) or "tight" (child is forced to fill the available space). Children with flex factors are alid out from first to last until all reamiing space has been allocated |
| margin, margins | double | 0        | The reserved space (pixels) on the onside of the widget. Can be a single value or a comma seperated list up up to 4 values (Top, Right, Bottom, Left) | |
| pad, padding   | double | 0        | The reserved space (pixels) on the inside of the widget. Can be a single value or a comma sperated list up up to 4 values (Top, Right, Bottom, Left) | |
| draggable         | bool   | false     | Widget can be dragged with the mouse. Refer to `ondrag` and `ondropped` events below| |
| droppable         | bool   | false     | Widget can be a trag target, allowing draggable widgets to be dropped onto this widget. Refer to the `ondrop` event below | |
| candrop           | string   |  | If specified, canDrop is a single or comma seperaated list of draggable widget ids that are permitted to be dropped onto this widget. If left empty, any draggable can be dropped onto this widget. If specified, only draggables with id's in the list are permitted | |
| tip, tooltip        | string    |   | A convenience method used to specify a simple tooltip. See [Tooltip](./Tooltip)|
| data               | id        |   | The datasource id. When specified, the widget is treated as a "prototype" and for each row retuned in the data set, a corresponding widget is created usng the widget as a template. Used to create multiple children from the prototype child. |
| color           | color  |         | The color of the widget, takes hex, RGB, and color names. Can be a single value or a comma seperated list of up to 4 colors  | 
| opacity         | double | 1       | The opacity of the widget and its children from 0.0 (invisible) - 1.0 (normal)  |
| rotate          | double     | 0 | The angle rotation of the widget as expressed as a value between 0-360 degrees.  |
| flip            | string (vertical, horizontal)    |   | Flips the widget across the specofied axis  |

For in-depth examples and full applications, [visit fml.dev](https://fml.dev/)!

## Properties
| Name            | Values | Description |
|-----------------|--------|-------------|
| visiblearea     | double   | Percent (0-100) of widget that is visible on screen              |
| visibleheight   | double   | Percent (0-100) of the widget's height that is visible on screen |
| visiblewidth    | double   | Percent (0-100) of the widget's width that is visible on screen  |
| viewwidth       | double   | The width in screen pixels of the rendered widget  |
| viewheight      | double   | The height in screen pixels of the rendered widget  |
| viewx           | double   | The global x coordiate of the rendered widget  |
| viewy           | double   | The global y coordiate of the rendered widget  |

## Events
| Name            | Description |
|-----------------|-------------|
| onscreen        | Fires the event string defined when the widget come on screen | 
| offscreen       | Fires the event string defined when the widget goes off screen | 
| ondrag          | When a widget is draggable, the onDrag event string is fired when the widget starts its drag operation | 
| ondropped       | When a draggable widget is dropped onto a droppable widget, the droppable's onDropped event string is fired. Bindings {drop.} refer to the data element of the dragged widget | 
| ondrop       | When a draggable widget is dropped onto a droppable widget, the drggable's onDrop event string is fired. This happens after the onDropped event. Bindings {drop.} refer to the data element of the dragged widget | 

### Other Links You May Find Useful:
- [Layout Basics](./Layout-Basics)
- [Box](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Box)
- [Row](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row)
- [Column](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Column)
- [Event](./Event)
- [Eval](./Eval)
