## Overview

The [`LINK`](./Link) widget creates a clickable wrapper around a widget. 

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
	- [Other Widget(s) You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
- To make a widget interactable without the graphical overhead that comes with using a `<BUTTON>`
- Application linking to a outside software for phoning / text(sms) messaging / emailing / facetime 
- To perform an event on less common user haptic feedback such as `doubletap`/`longpress`

#### Ideals:
- Before using a link ensure a `<BUTTON>` would not suffice for your use-case for uniformity.

#### Restrictions:
- You may only choose one of the following attributes within a `<LINK>` widget: `url` / `onclick` / `ondoubletap` / `onlongpress` 

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id    | string   | null     | The id of the widget used for databinding. |
| enabled | bool  | 'true'  | Whether or not you can click the link. |
| hint | string  | null  | hint text indicating what the link will do |
| url | string  | null  | The url the link activates on click/tap |
| onclick | string  | null  | The event the link activates on click/tap |
| onlongpress | string  | null  | The event the link activates on a long press |
| ondoubletap | string  | null  | The event the link activates on a double click/tap |

## Examples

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
![Links](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/drawers.gif)

### Other Widget(s) You May Find Useful:
- [Events](./Event)

You can also open() and close() using the drawer ID
