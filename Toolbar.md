## Overview  <!-- omit in toc -->
The [`TOOLBAR`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Toolbar) is a specialized widget to display a large amount of actions horizontally. It has adaptive sizing and built-in overflow handling.

#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
		- [Parent:](#parent)
		- [Children:](#children)
- [Widget Attributes](#widget-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
	- [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`TOOLBAR`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Toolbar) is the best widget to handle a lot of interactive widgets in one area. Because its adaptive to screen width it has an expandable menu for children that do not fit. 

#### Ideals:
 - `TOOLBAR` looks best if the children are all similar sizes with a `itemwidth` matching or slightly larger than the widest child similarly the height should match the highest child or slightly higher.
 - The `TOOLBAR` is intended to be placed at a high level because it expands the full screen width

#### Restrictions: 
> The `itemwidth` attribute will cut off any children with a width greater than that value

> The `TOOLBAR` wants to be 100% the width of the screen and does not shrink to less than that

#### Parent: 
Any full screen widget

#### Children:
Any but aligns best with single function interactive widgets, ie [`BUTTON`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Button)

## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| height | Int | n/a | Toolbar height |✔|
| itemwidth | Int | n/a | Width of largest child |✔|
| color | Color | Theme.primaryColor | Color of bar | |
| align | String | spacebetween/spacearound | Children alignment | |

## Examples

###### (*fig. a*)
```xml
<TOOLBAR align="spacebetween" color="#272730" height="100" itemwidth="120">
	<SHAPE width="300" height="90" color="purple">
		<CARD>
			<TEXT size="12" weight="bold" databroker='ADDRESS1'> Month: </TEXT>
			<AUTOCOMPLETE id='ac' databroker="ADDRESS1" text='{Label}' />
		</CARD>
	</SHAPE>
	<BUTTON onclick="scroll('up',50)" type="fab" title="Back to Top" tooltip="Back to Top">
		<ICON color="white" icon="keyboard_arrow_up" size="28"/>
	</BUTTON>
	<BUTTON onclick="scroll('down',50)" type="fab" title="Back to Top" tooltip="Back to Top">
		<ICON color="white" icon="keyboard_arrow_down" size="28"/>
	</BUTTON>
	<SHAPE type="circle" width="120" height="50" color="yellow">
		<CENTER>
			<SHAPE type="circle" width="110" height="45" color="red">
				<CENTER><TEXT style="h5" color="yellow">Special</TEXT></CENTER>
			</SHAPE>
		</CENTER>
	</SHAPE>
	<SHAPE width="50" height="80" color="pink">
		<TEXT color="white">Upload</TEXT>
	</SHAPE>
	<BUTTON title="Recycle" tooltip="Recycle" color="green">
		<ICON color="white" icon="language" size="28"/>
	</BUTTON>
	<BUTTON onclick="back()" title="Go Back" tooltip="Go Back">
		<ICON color="blue" icon="arrow_back" size="28"/>
	</BUTTON>
	<SHAPE width="1000" height="20" color="orange">
		<TEXT color="white">Name: </TEXT>
	</SHAPE>
	<BUTTON onclick="save()" title="Go Back" tooltip="Go Back">
		<ICON color="grey" icon="save" size="18"/>
	</BUTTON>
	<BUTTON onclick="save()" title="Go Back" tooltip="Go Back">
		<ICON color="yellow" icon="save" size="28"/>
	</BUTTON>
	<BUTTON onclick="save()" title="Go Back" tooltip="Go Back">
		<ICON color="orange" icon="save" size="38"/>
	</BUTTON>
	<BUTTON onclick="save()" title="Go Back" tooltip="Go Back">
		<ICON color="red" icon="save" size="48"/>
	</BUTTON>
</TOOLBAR>
```

###### (*img. a*)
Here is a canvas page with a sheet button positioned at the bottom
![POPOVER](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/TOOLBAR-FIGA.png)

### Other Widgets You May Find Useful
- [`BUTTON`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Button)  
