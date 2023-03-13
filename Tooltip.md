## Overview

The [`TOOLTIP`](./Tooltip) wraps its parent widget and creates a mouseover area around it. The `TOOLTIP` can contain other widgets and is displayed based on the `openMethod` property specified.

#### Table of Contents

- [Overview](#overview)
    - [Table of Contents](#table-of-contents)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
- To display information about an element. Can be trigger by hover (default on mouse attached devices, on tap, on longpress (default on mobile) or manually using Open() and close() methods.

#### Ideals:
- When additinal information is required
- Tooltip is not as commonly used on mobile devices.

#### Restrictions:
- `TOOLTIP` has been revised to V2 which allows for widget content. Tooltip V1 is still supported and used when the tooltip has a "label" attribute.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | string  | null    | The id of the widget used for databinding. |
| color           | string  | null    | The color of the tooltip background        |
| arrow           | boolean | true    | If the tooltip bubble show include the callout arrow |
| padding, pad    | int     | 14      | The padding between the tooltip background edges and the content |
| radius          | int     | 8       | The background corner rounding radius |
| position        | string  | rightCenter | The prefrrred position of the tooltip. See `Tooltip Position` below |
| modal           | boolean | false   | If the tooltip should display as a modal window with a background mask |
| timeout         | int     | 0       | The timeout in milliseconds before the modal automatically closes |
| distance        | int     | 10      | The distance the tooltip is from the target |
| openMethod      | string  | tap (mouse), longpress (no mouse) | The preferred method of opening/closing the tooltip. Values are `hover`, `tap`, `longpress` and `manual` |

## Methods
| Name            | Type   | Description |
|-----------------|--------|-------------|
| open()          |        | Opens the tooltip. Invoked in using &lt;id>.open() | |
| close()         |        | Closes the tooltip. Invoked in using &lt;id>.close() | |

## Tooltip Position
![Tooltip](https://fml.dev/assets/images/docs/tooltip_placement.png)

## Examples

###### (*fig. a*)
A [`TOOLTIP`] within an [`ICON`].   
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

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/tooltip-example1.xml&amp;title=Tooltip&nbsp;Example1)

