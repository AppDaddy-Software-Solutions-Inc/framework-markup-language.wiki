## Overview  <!-- omit in toc -->
The [`POPOVER`](./Popover) widget allows a user to open and display a popover option by tapping an icon. The `POPOVER` items should be related to the icon. `POPOVER` takes two or more `ITEM` children placing them in a build-in button list. 

#### Table of Contents <!-- omit in toc -->
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Design Restrictions:](#design-restrictions)
    - [Children:](#children)
- [Widget (`POPOVER`) Attributes](#widget-popover-attributes)
- [Child (`ITEM`) Widget Attributes](#child-item-widget-attributes)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
  - [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`POPOVER`](./Popover) creates a button wherever you place it and clicking the button opens the popover button list from the position of the button. It can be brought up and dismissed on the same page preventing the need to overload a page with buttons, therefore a very useful widget where space is limited and when having all the button functions accessible within 1 extra click or tap is a good solution. It is a user dismissible widget so it does not impede the order or flow of user interaction.

#### Ideals:
 - Children items in a popover should be considered single action buttons that can be used at all times and not based on any state
 - A page should not contain too many popovers, they are supplemental to uncluttering layout
 - A popover should not contain any functions that are repeated often as it takes an extra click or tap to access them
 - The items should not contain bindings, popover menus should be a constant
 - Popover and its children should be conventionally labelled, simple functions

#### Design Restrictions: 
> Popover does not remain open after click or tap on an button item, consider a [`MODAL`](./Modal) if you need to click or tap multiple options

> Popover does not provide text outside of the button item label, consider custom buttons [`BUTTON`](./Button) if the user requires more related information

#### Children:
`ITEM` ([*fig. a*](#fig-a))

## Widget (`POPOVER`) Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| enabled | bool | true | Popover interactable | |
| label | string | "" | Open button label | |
| icon | icon | more_vert | Open button icon |✔|
| color | color | grey | Color of icon/label | |

## Child (`ITEM`) Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| onclick | event | n/a | Event to call on click/tap |✔|
| label | string | "" | Item button label |✔|

## Examples

###### (*fig. a*)
```xml
<FML>
    <BOX layout="column" valign="between" halign="end" height="400" width="400">
        <BOX height="350" width="1000" color="#F8FAFB">
            <INPUT value="" lines="5" width="400"/>
            <SCRIBBLE id="s" height="200" width="400" />
        </BOX>
        <ROW valign="center" halign="end" width="400">
            <POPOVER enabled="=!noe({s.value})" color="=noe({s.value}) ? black : blue" icon="save" label="Save">
                <ITEM label="Save to Cache" onclick=""></ITEM>
                <ITEM label="Save to Cloud" onclick=""></ITEM>
                <ITEM label="Save to Disk" onclick=""></ITEM>
            </POPOVER>
        </ROW>
    </BOX>
</FML>
```

###### (*img. a*)
Here is a canvas page with a sheet button positioned at the bottom
![POPOVER](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/popover.png)

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/popover-example1.xml?title=Popover&nbsp;Example1)

### Other Widgets You May Find Useful
- [`BUTTON`](./Button) 
- [`MODAL`](./Modal) 
- [`ICON`](./Icon) 
