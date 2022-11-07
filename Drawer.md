## Overview

The [`DRAWER`](./Drawer) widget adds open/closable sliding drawer overlays which do not take up screen space when closed.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
  - [Other Widget(s) You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
Drawer allows for more widget real-estate without leaving, permanently obstructing or growing the templates visible area. This can be really powerful for storing widgets that may not relate directly to the main content but need a way to be accessed easily. 

#### Ideals:
- In most cases a template should only have a single drawer, however we don't impose this. 
- Because drawers are used sparingly and are not always displayed, important information should not be stored within them and try to keep the content(s) similar when using in multiple templates.
- Drawer is really useful for when a page is designed to be full screen but to adjust settings the user would have to scroll or open a `MODAL` - `DRAWER` provides a compelling use-case as the user maintains the main page focus and can slide the drawer open and adjust the settings without page interruption/screen clutter.

#### Restrictions:
- Only 1 drawer can be in the open position at a time
- `DRAWER` must be a direct child of the `TEMPLATE`

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id    | string   | null     | The id of the widget used for databinding. | ✔️ |
| visible | bool  | true  | Whether or not you can click the link. | |
| side | string  | null  | The event the link activates on click/tap | ✔️ |
| handle | bool  | false  | handle indicating a drawer and can be used to drag | |
| size | string  | 100%  | The max size a drawer can open to | |

## Examples
This Drawer playground lets you get a feel for how drawers work because they are the most interactive layout widget, try it out yourself or view the .gif below 
```xml
<FML>
    <DRAWER id="topd" side="top">
        <BOX color="#f1E393A0,#DFE8F5" start="bottom" end="top" center="true">
            <BUTTON onclick="close('topd');"><TEXT value="TOP DRAWER" /><ICON icon="close" size="20" /></BUTTON>
        </BOX>
    </DRAWER>
    
    <DRAWER id="bottomd" side="bottom" size="600" handle="true">
        <BOX color="#f1E393A0,#DFE8F5" start="top" end="bottom" center="true">
            <BUTTON onclick="close('bottomd');"><TEXT value="BOTTOM DRAWER" /><ICON icon="close" size="20" /></BUTTON>
        </BOX>
    </DRAWER>
    
    <DRAWER id="leftd" side="left" size="200">
        <BOX color="#f111998e,#38ef7d" start="right" end="left" center="true">
            <BUTTON onclick="close('leftd');"><TEXT value="LEFT DRAWER" /><ICON icon="close" size="20" /></BUTTON>
        </BOX>
    </DRAWER>
    
    <DRAWER id="rightd" side="right" size="300" handle="true">
        <BOX color="#f111998e,#38ef7d" start="left" end="right" center="true">
            <BUTTON onclick="close('rightd');"><TEXT value="RIGHT DRAWER" /><ICON icon="close" size="20" /></BUTTON>
        </BOX>
    </DRAWER>

    <POS top="={SYSTEM.screenheight}/2 - 60">
        <ROW width="100%" center="true">
            <BUTTON onclick="open('topd')"><ICON icon="keyboard_double_arrow_down" /></BUTTON>
        </ROW>
    </POS>
    <POS bottom="={SYSTEM.screenheight}/2 - 60">
        <ROW width="100%" center="true">
            <BUTTON onclick="open('bottomd')"><ICON icon="keyboard_double_arrow_up" /></BUTTON>
        </ROW>
    </POS>
    <POS left="={SYSTEM.screenwidth}/2 - 60">
        <COL height="100%" valign="center">
            <BUTTON onclick="open('leftd')"><ICON icon="keyboard_double_arrow_right" /></BUTTON>
        </COL>
    </POS>
    <POS right="={SYSTEM.screenwidth}/2 - 60">
        <COL height="100%" center="true">
            <BUTTON onclick="open('rightd')"><ICON icon="keyboard_double_arrow_left" /></BUTTON>
        </COL>
    </POS>
</FML>
```
![Drawer](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/drawers.gif)


![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/drawer-example1.xml?title=Drawer&nbsp;Example1)

### Other Widget(s) You May Find Useful:
- [Events](./Event)
- [TEMPLATE](./Template)

