# WIP Update

Button has been simplified as flutter depreciated the old system

Now button has 3 types:
- text (default)
- outlined
- elevated

attributes
- label
- onclick
- type
- color
- radius
- enabled

### (Old below) 

## Overview  <!-- omit in toc -->
The `<BUTTON>` widget provides a stylized way for a user to signal an event with one or more actions from a click input.

Internally there are two function capabilities of buttons:
1. Stateless
2. Stateful

_Stateless_ buttons are created with the base `<BUTTON>` widget attributes and perform an action on click

_Stateful_ buttons contain `<STATE>` children for each state that `<BUTTON>` adopts for enhanced functional ability


#### Table Of Contents
- [Overview](#overview)
    - [Table Of Contents](#table-of-contents)
- [Usage](#usage)
    - [Stateless Buttons](#stateless-buttons)
    - [Stateful Buttons](#stateful-buttons)
    - [Button Types](#button-types)
        - [flat](#flat)
        - [raised](#raised)
        - [outline](#outline)
        - [icon](#icon)
        - [fab](#fab)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
      - [Children:](#children)
- [Attributes](#attributes)
    - [Base Widget](#base-widget)
    - [Stateful](#stateful)
- [Examples](#examples)
    - [Stateless](#stateless)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
        - [(*fig. b*)](#fig-b)
        - [(*img. b*)](#img-b)
        - [(*fig. c*)](#fig-c)
        - [(*img. c*)](#img-c)
        - [(*fig. d*)](#fig-d)
        - [(*img. d*)](#img-d)
        - [(*fig. e*)](#fig-e)
        - [(*img. e*)](#img-e)
    - [Stateful](#stateful-1)
        - [(*fig. f*)](#fig-f)
        - [(*img. f*)](#img-f)
  - [Other Links You May Find Useful:](#other-links-you-may-find-useful)



## Usage

#### Stateless Buttons
Buttons that perform a singular function in the form of an onclick action can be stateless. 
eg: a button that on click opens a modal window.
#### Stateful Buttons
Buttons that have extended functionality and can contain enhanced visual indications through state.
eg: a toggle button with 2 states, on/off, each state triggers a separate action, switches to the other state and stylizes the button clearly indicating the toggle state.

#### Button Types
###### flat 
[Flat Button (*fig. a*)](#fig-a)
Flat buttons are the easiest to customize and the least intrusive, they can take on any content and blend well as they are lightly stylized. 
*Minimum Width: 88px, Minimum Height: 36px

###### raised
[Raised Button (*fig. b*)](#fig-b)
Raised buttons are indicative of a 3d button to give a clear indication they are clickable. They are great are holding most content but should only be used in clear action instances.
eg: A login screen contains a raised button to login but the password reset and create account are flat buttons to not distract from the flow.

###### outline
[Outline Button (*fig. c*)](#fig-c)
Outline buttons are transparent in the center letting the background through with a thin border. They are good for highlighting an action subtly with a short straightforward text child. 
*Ensure the color has contrast with the background they are presented on.

###### icon
[Icon Button (*fig. d*)](#fig-d)
Icons buttons are useful for small discrete actions as they don't use much space and usually contain an `<ICON>` child. Only use an icon button where its function is obvious and commonly understood, especially if a `TEXT` child is not present.
eg: A checkbox button next to a list item

###### fab
[FAB Button (*fig. e*)](#fig-e)
FAB (Floating Action Buttons) are useful when you need to prompt a user that there is a specific action / common function they should likely click.
eg: A user navigates to a contacts page, likely they are either searching for or adding a new contact which we could easily prompt for with a FAB.

#### Ideals:
- Limit the amount of buttons on each screen to as few as functionally possible. 
- If a screen requires a lot of buttons group them by function and use similar styling.
- Allocate space respectful to how important /  their function is
- Text should be short and concise in plain language
- Heavily customized buttons should use flat button and rely on inner elements for stylization
- Buttons should be located near any page element they can modify without themselves being wrapped in the element being modified.

#### Restrictions: 
FAB and Icon buttons have a maximum radius of 56 pixels.

##### Children:
Any, by default children will be centered in an expandable row.

## Attributes
#### Base Widget 

| Name    | Type   | Req | Defaults to      | Description                                                                   |
|---------|--------|:---:|------------------|-------------------------------------------------------------------------------|
| type    | String |  ✔  | "flat"           | Button styles: flat / raised / outline / icon / fab                           |
| label   | String |  ✔  | first text child | Label acts as a default text if none is provided and as an accessibility name |
| color   | Color  |     | type dependent   | Base color style for the button                                               |
| width   | double |     | n/a              | Sets a button width preventing children from expanding the button             |
| enabled | bool   |     | true             | Disables button onclick if set to false                                       |
| onclick  | URI    |     | n/a              | onclick action(s) that happens when clicked                                     |

#### Stateful 

`<BUTTON>`

| Name    |   Type   | Req | Defaults to      | Description                                                                   |
|---------|----------|:---:|------------------|-------------------------------------------------------------------------------|
| state   |  String  |  ✔* |    n/a           | The state of the button, must match the `id` attribute of a `<STATE>` child |

`<STATE>`

| Name    | Type   | Req | Defaults to      | Description                                                                   |
|---------|--------|:---:|------------------|-------------------------------------------------------------------------------|
|   id    | String |  ✔* | n/a             | The id of the state to link to its `<BUTTON>` parent's 'state'           |

__*only required for Stateful buttons__

[Toggle Button State Example (*fig. f*)](#fig-f)


## Examples

#### Stateless

###### (*fig. a*)
###### (*img. a*)
> Flat Button

![Flat Button](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/flat-btn.png)
```xml
<ROW>
    <PADDING all="50">
        <BUTTON onclick="event?param=value" label="Flat Button" color="orange" type="flat"/>
    </PADDING>
    <PADDING all="50">
        <BUTTON onclick="event?param=value" label="Tile 1" color="grey" type="flat">
            <SHAPE width="300" height="300" type="box">
                <COLUMN height="300" valign="center">
                    <ROW width="300" halign="center">
                        <ICON size="36" color="blue" icon="info_outline"/> 
                        <PADDING left="10" top="2">
                            <TEXT color="white" size="28" label="Custom Tile"/>
                        </PADDING>
                    </ROW>
                </COLUMN>
            </SHAPE>
        </BUTTON>
    </PADDING>
</ROW>
```

---

###### (*fig. b*) 
###### (*img. b*)
> Raised Button

![Raised Button](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/raised-btn.png)
```xml
<BUTTON onclick="event?param=value" label="Search" color="blue" type="raised">
    <ICON color="white" icon="search"/>
</BUTTON>
```

---

###### (*fig. c*) 
###### (*img. c*)
> Outline Button

![Outline Button](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/outline-btn.png)
```xml
<SHAPE width="200" height="200" color="red">
    <PADDING all="50">
        <BUTTON type="outline" color="yellow" label="Outlined"/>
    </PADDING>
</SHAPE>
```

---

###### (*fig. d*) 
###### (*img. d*)
> Icon Button

![Icon Button](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/icon-btn.png)
```xml
<BUTTON type="icon">
    <COLUMN height="56" valign="end">
        <ROW width="56" halign="center">
            <ICON icon="face" size="22" color="black"/>
        </ROW>
        <ROW width="56" halign="center">
            <PADDING bottom="10">
                <TEXT label="Profile"  size="7" color="grey"/>
            </PADDING>
        </ROW>
    </COLUMN>
</BUTTON>
```

---

###### (*fig. e*) 
###### (*img. e*)
> Floating Action Button

![FAB Button](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/fab-btn.png)
```xml
<SHAPE type="box" radius="100" color="green">
    <PADDING all="22">
        <BUTTON type="fab">
            <ICON size="36" color="blue" icon="phone" />
        </BUTTON>
    </PADDING>
</SHAPE>
```

---

#### Stateful
_WIP__

###### (*fig. f*) 
###### (*img. f*)
> Toggle Flat Button

![Toggle State Button](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/toggle-btn.png)
```xml
<BUTTON state="off">
    <STATE id="on" onclick="set?state=off,show?modal=m1" type="flat" color="transparent" width="100">
        <ICON size="32" color="green" icon="play_circle_outline" />
        <TEXT label="Toggle" dynamicsize="18" color="green"/>
    </STATE>
    <STATE id="off" onclick="set?state=on" type="flat" color="transparent" width="100">
        <ICON size="32" color="grey" icon="remove_circle_outline" />
        <TEXT label="Toggle" dynamicsize="18" />
    </STATE>
</BUTTON>
```

---

### Other Links You May Find Useful:
- [Column/Row](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row-Column-Widgets-XML-Attributes)
- [Shape](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Shape-Widget)
- [Toolbar](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/HEADER-&-FOOTER-XML-Template-(inc.-Breadcrumb-&-Toolbar))
- [Menu](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Menu-Widget)
