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
| id              | string | null    | The id of the widget used for databinding. |
| label           | string | null    | The text displayed in the tooltip.         |

![Tooltip](https://fml.dev/assets/images/docs/tooltip_placement.png)

## Examples

###### (*fig. a*)
A [`TOOLTIP`] around an [`ICON`].   
```xml
<FML>
        <CENTER>
	<COLUMN>
		<ICON icon="mood" color="red">
			<TIP id="tip" pad="15" openMethod="yellow">	
				<COLUMN expand="false">
					<ICON icon="close" color="yellow"/>
					<ICON icon="close" color="green"/>
					<ICON icon="close" color="red"/>
					<ICON icon="close" color="blue"/>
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

###### (*img. a*)
![Tooltip Example](https://fml.dev/assets/images/docs/tooltip.png)


![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/tooltip-example1.xml&amp;title=Tooltip&nbsp;Example1)

## Other Widgets You May Find Useful:
- [`ICON`](./Icon)

