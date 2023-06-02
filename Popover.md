## Overview  <!-- omit in toc -->
The [`POPOVER`](./Popover) widget allows a user to open and display a popover option by tapping an icon. The `POPOVER` items should be related to the icon. `POPOVER` takes two or more `ITEM` children placing them in a build-in button list. 

#### Table of Contents <!-- omit in toc -->
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Design Restrictions:](#design-restrictions)
    - [Children:](#children)
- [Attributes :: VisibleWidget (inherited attributes)](#attributes--visiblewidget-inherited-attributes)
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

## Attributes :: [VisibleWidget](./VisibleWidget) (inherited attributes)

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| label | string | "" | Open button label | |
| icon | icon | more_vert | Open button icon | |
| enabled | bool | true | Popover interactable | |
| data | datasource id | n/a | Populate the Popover from a datasource | |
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
    <CENTER>
        <BOX layout="column" center="true" height="400" width="100%">
            <BOX height="200" width="300" color="#F1F5F7" valign="between">
                <INPUT value="" lines="5" width="300" />
                <ROW valign="center" halign="end" width="300">
                    <POPOVER color="blue" icon="save" label="Save">
                        <ITEM label="Save to Cache" onclick=""></ITEM>
                        <ITEM label="Save to Cloud" onclick=""></ITEM>
                        <ITEM label="Save to Disk" onclick=""></ITEM>
                    </POPOVER>
                </ROW>
            </BOX>
        </BOX>
    </CENTER>
</FML>
```

###### (*img. a*)
Using a popover to allow for multiple similar options 
![POPOVER](https://fml.dev/images/docs/popover.png)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/popover-example1.xml)

### Other Widgets You May Find Useful
- [`BUTTON`](./Button) 
- [`MODAL`](./Modal) 
- [`ICON`](./Icon) 
