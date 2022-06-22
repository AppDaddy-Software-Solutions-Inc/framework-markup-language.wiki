## Overview  <!-- omit in toc -->
The [`POPOVER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Popover) widget allows a user to open and display a popover selection. The `POPOVER` items are like an expanded option choice and should be closely related. `POPOVER` takes two or more children placing them in a build-in button list. It is a very useful widget where space is limited and when having all the button functions accessible within 1 extra click or tap is acceptable.

#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Design Restrictions:](#design-restrictions)
		- [Parent:](#parent)
		- [Children:](#children)
- [Widget (`POPOVER`) Attributes](#widget-popover-attributes)
- [Child (`ITEM`) Widget Attributes](#child-item-widget-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
	- [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`POPOVER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Sheet) creates a button wherever you place it and clicking the button opens the popover button list from the position of the button. It can be brought up and dismissed on the same page preventing the need to overload a page with buttons. It is a user dismissible widget so it does not impede the order or flow of user interaction.

#### Ideals:
 - Children items in a popover should be considered single action buttons that can be used at all times and not based on any state
 - A page should not contain too many popovers, they are supplemental to uncluttering layout
 - A popover should not contain any functions that are repeated often as it takes an extra click or tap to access them
 - The children should not rely on stateful information
 - Popover and its children should be conventionally labelled, simple functions

#### Design Restrictions: 
> Popover does not remain open after click or tap on an button item, consider a [`SHEET`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Sheet) if you need to click or tap multiple options

> Popover does not provide text outside of the button item label, consider a [`SHEET`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Sheet) if the user requires more related information

#### Parent: 
Any

#### Children:
`ITEM` ([*fig. a*](#fig-a))

## Widget (`POPOVER`) Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| enabled | bool | true | Popover openable | |
| label | String | "" | Open button label | |
| icon | Icon | more_vert | Open button icon |✔|
| color | Color | grey | Color of icon/label | |


## Child (`ITEM`) Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| onclick | Event | n/a | Event to call on click/tap |✔|
| label | String | "" | Item button label |✔|

## Examples

###### (*fig. a*)
```xml
<POPOVER color="blue" icon="save">
	<ITEM label="Save" onclick="save()" />
	<ITEM label="Save As" onclick="saveAs()" />
	<ITEM label="Export" onclick="export()" />
</POPOVER>
```

###### (*img. a*)
Here is a canvas page with a sheet button positioned at the bottom
![POPOVER](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/POPOVER-FIGA.png)

### Other Widgets You May Find Useful
- [`SHEET`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Sheet) 
- [`ICON`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Icon) 
