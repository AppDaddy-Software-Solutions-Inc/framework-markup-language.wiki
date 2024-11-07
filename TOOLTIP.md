## Overview

The &lt;TOOLTIP/> can be used inside any [viewable](./ViewableWidget) widget. The &lt;TOOLTIP/> can contain other widgets and is displayed based on the **gesture** attribute specified.<br><br>The tooltip widget is typically used to display information about the widget itself. It can be triggered by mouse **hover**, **tap**, **longpress** or manually using the **Open()** and **Close()** methods.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| color           | string  | null    | The color of the tooltip background        |
| arrow           | boolean | true    | If the tooltip bubble show include the callout arrow |
| padding/pad    | int     | 10      | The padding between the tooltip background edges and the content |
| radius          | int     | 8       | The background corner rounding radius |
| position        | string  | rightCenter | The preferred position of the tooltip. See `Tooltip Position` below |
| modal           | boolean | false   | If the tooltip should display as a modal window with a background mask |
| timeout         | int     | 0       | The timeout in milliseconds before the modal automatically closes |
| distance        | int     | 8       | The distance the tooltip is from the target |
| gesture         | string  | hover   | The preferred method of opening/closing the tooltip. <li>**hover**</li><li>**tap**</li><li>**longpress**</li><li>**manual**</li>|

## Methods
| Name            | Type   | Description |
|-----------------|--------|-------------|
| open()          |        | Opens the tooltip. Invoked in using &lt;id>.open() | |
| close()         |        | Closes the tooltip. Invoked in using &lt;id>.close() | |

## Tooltip Position
![Tooltip](https://fml.dev/images/docs/tooltip_placement.png)

## Examples

###### Example #1 : a simple tooltip within an &lt;ICON/>(./Icon).   
```xml
<FML>
	<CENTER>
		<COLUMN expand="false">
			<ICON icon="mood" color="yellow">
				<TIP id="tip" pad="15" position="leftend" distance="20">	
					<COLUMN expand="false">
						<ICON icon="close" color="yellow"/>
						<TEXT value="hello world" size="18"/>
					</COLUMN>
				</TIP>
			</ICON>
			<BUTTON onclick="tip.open()"><TEXT value="OPEN"/></BUTTON>
			<BUTTON onclick="tip.close()"><TEXT value="CLOSE"/></BUTTON>
		</COLUMN>
	</CENTER>
</FML>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/tooltip-example1.xml)

