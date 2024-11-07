## **&lt;TOOLTIP/>** : [**ViewableWidget**](./ViewableWidget)

The &lt;TOOLTIP/> (or &lt;TIP/>) widget can be a direct child of any [viewable](./ViewableWidget) widget. The &lt;TOOLTIP/> can contain other widgets and is displayed based on the **gesture** attribute specified.<br><br>The tooltip widget is typically used to display information about the widget itself. It can be triggered by mouse **hover**, **tap**, **longpress** or manually using the **Open()** and **Close()** methods.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| color           | string  |     | The color of the tooltip background        |
| arrow           | boolean | true    | If the tooltip bubble should include the callout arrow |
| padding/pad    | int     | 10      | The padding between the tooltip background edges and the content |
| radius          | int     | 8       | The background corner rounding radius |
| position        | string  | rightCenter | The preferred position of the tooltip.<br><br><li>**leftStart**</li><li>**leftCenter**</li><li>**leftEnd**</li><li>**topStart**</li><li>**topCenter**</li><li>**topEnd**</li><li>**bottomStart**</li><li>**bottomCenter**</li><li>**bottomEnd**</li><li>**rightStart**</li><li>**rightCenter**</li><li>**rightEnd**</li><br>Refer to *Tooltip Positioning* below. |
| modal           | boolean | false   | If the tooltip should display as modal |
| timeout         | int     |         | The timeout in milliseconds before the tooltip automatically closes |
| distance        | int     | 8       | The distance, in pixels, the tooltip callout is positioned from the target widget |
| gesture         | string  | hover   | The preferred method of opening/closing the tooltip. <li>**hover**</li><li>**tap**</li><li>**longpress**</li><li>**manual**</li>|
| cursor  | string | click |<li>**alias** → A cursor indicating that the current operation will create an alias of, or a shortcut of the item</li><li>**allScroll** → A cursor indicating scrolling in any direction</li><li>**basic** → The platform-dependent basic cursor</li><li>**cell** → A cursor indicating selectable table cells</li><li>**click** → A cursor that emphasizes an element being clickable, such as a hyperlink</li><li>**contextMenu** → A cursor indicating somewhere the user can trigger a context menu</li><li>**copy** → A cursor indicating that the current operation will copy the item</li><li>**disappearing** → A cursor indicating that the current operation will result in the disappearance of the item</li><li>**forbidden** → A cursor indicating an operation that will not be carried out</li><li>**grab** → A cursor indicating something that can be dragged</li><li>**grabbing** → A cursor indicating something that is being dragged</li><li>**help** → A cursor indicating help information</li><li>**move** → A cursor indicating moving something</li><li>**noDrop** → A cursor indicating somewhere that the current item may not be dropped</li><li>**none** → Hide the cursor</li><li>**precise** → A cursor indicating precise selection, such as selecting a pixel in a bitmap</li><li>**progress** → A cursor indicating the status that the program is busy but can still be interacted with</li><li>**resizeColumn** → A cursor indicating resizing a column, or an item horizontally</li><li>**resizeDown** → A cursor indicating resizing an object from its bottom edge</li><li>**resizeDownLeft** → A cursor indicating resizing an object from its bottom-left corner</li><li>**resizeDownRight** → A cursor indicating resizing an object from its bottom-right corner</li><li>**resizeLeft** → A cursor indicating resizing an object from its left edge</li><li>**resizeLeftRight** → A cursor indicating resizing an object bidirectionally from its left or right edge</li><li>**resizeRight** → A cursor indicating resizing an object from its right edge</li><li>**resizeRow** → A cursor indicating resizing a row, or an item vertically</li><li>**resizeUp** → A cursor indicating resizing an object from its top edge</li><li>**resizeUpDown** → A cursor indicating resizing an object bidirectionally from its top or bottom edge</li><li>**resizeUpLeft** → A cursor indicating resizing an object from its top-left corner</li><li>**resizeUpLeftDownRight** → A cursor indicating resizing an object bidirectionally from its top left or bottom right corner</li><li>**resizeUpRight** → A cursor indicating resizing an object from its top-right corner</li><li>**resizeUpRightDownLeft** → A cursor indicating resizing an object bidirectionally from its top right or bottom left corner</li><li>**text** → A cursor indicating selectable text</li><li>**verticalText** → A cursor indicating selectable vertical text</li><li>**wait** → A cursor indicating the status that the program is busy and therefore can not be interacted with</li><li>**zoomIn** → A cursor indicating zooming in</li><li>**zoomOut** → A cursor indicating zooming out</li> |
## Methods
| Name            | Description |
|-----------------|-------------|
| open()          | Opens the tooltip. Invoked in using &lt;id>.open() | |
| close()         | Closes the tooltip. Invoked in using &lt;id>.close() | |

## Tooltip Positioning
![Tooltip](https://fml.dev/images/docs/tooltip_placement.png)

## Examples

###### Example #1 : a simple [&lt;ICON/>](./Icon) tooltip.   
```xml
<ICON icon="mood" color="yellow">
  <TOOLTIP id="tip" pad="15" position="leftend" distance="20">	
       <COLUMN expand="false">
	   <ICON icon="close" color="yellow"/>
	   <TEXT value="hello world" size="18"/>
	</COLUMN>
  </TOOLTIP>
</ICON>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/tooltip-example1.xml)

