# DEPRECATED 

## Overview  <!-- omit in toc -->
The [`SHEET`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Sheet) widget allows a user to open and display a bottom sheet. The bottom sheet can contain relevant options or adjustments to the page it is part of. `SHEET` takes one or more children placing them in a build-in self-wrapping [`ROW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row). The benefit sheet brings to a page is that it can hold situational options without taking up a lot of space on a page.

#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Design Restrictions:](#design-restrictions)
		- [Parent:](#parent)
		- [Children:](#children)
- [Widget Attributes](#widget-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
	- [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`SHEET`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Sheet) creates a button wherever you place it and clicking the button opens the sheet from the bottom of the screen. It can be used as a prompt on page load with the attribute `open="true"` or as a optional settings menu that can be brought up and dismissed on the same page preventing the need to navigate or waste space on a page. It is a user dismissible widget so it should multiple functions and controls.

#### Ideals:
 - Children in sheet should be optional settings directly related to the page
 - A page should be overall functional without the user requiring use of the sheet
 - If a option is only set once consider using a modal as a stronger non dismissible prompt
 - If you need a multi function selection that is straightforward to the user about its function consider a [`POPOVER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Popover)
 - If the user may want to set a option in the sheet immediately consider automatically opening the sheet on load with the attribute `open="true"`

#### Design Restrictions: 
> The height of the sheet must leave enough room for children to fit on devices with a small width, testing with a width of 360px is a safe standard

> The sheet should not be used as a Yes/No option, it does not dismiss automatically and a modal is the correct widget for that situation

> The sheet should not contain vital controls or information about the page, those should be on the page itself

#### Parent: 
Any

#### Children:
Any

## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| open | bool | false | Should sheet open on load |✔|
| label | String | "" | Open button label |✔|
| height | Int | 1/3rd of the screen height | Height of the sheet | |
| icon | Icon | keyboard_arrow_up | Open button icon | |
| color | Color | grey | Color of icon/label | |

## Examples

###### (*fig. a*)
```xml
<SHEET open="false" color="blue" icon="keyboard_arrow_up" label="Show Controls" height="100">
	<BUTTON color="blue" label="Redo" onclick="redo()">Redo</BUTTON>
	<BUTTON color="blue" label="Undo" onclick="undo()">Undo</BUTTON>
</SHEET>
```

###### (*img. a*)
Canvas page with a sheet button positioned at the bottom, shown open/closed
![SHEET](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/SHEET-FIGA.png)

### Other Widgets You May Find Useful
- [`BUTTON`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Button) 
- [`ICON`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Icon) 
- [`MODAL`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/MODAL)
- [`POPOVER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Popover)