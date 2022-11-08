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
    <ROW halign="around">
        <LINK url="mailto:info@appdaddy.co">
            <COL halign="center" valign="center">
                <ICON icon="email_outlined" size="30" color="black"/>
                <BOX height="20" width="0"/>
                <TXT value="info@appdaddy.co" color="black" width=""/>
            </COL>
        </LINK>
        <LINK url="tel:16133406481">
            <COL halign="center" valign="center">
                <ICON icon="local_phone_outlined" size="30" color="black"/>
                <BOX height="20" width="0"/>
                <TXT value="+1.613.340.6481" color="black" width=""/>
            </COL>
        </LINK>
        <LINK onclick="open('https://discord.gg/NEXAXmNXTZ')">
            <COL halign="center" valign="center">
                <IMAGE url="https://cdn-icons-png.flaticon.com/512/5968/5968898.png" height="30" />
                <BOX height="20" width="0"/>
                <TXT value="FML Discord" color="black" width=""/>
            </COL>
        </LINK>
    </ROW>
</FML>
```
![Links](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/link.png)

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/link-example1.xml?title=Link&nbsp;Example1)

### Other Widget(s) You May Find Useful:
- [BUTTON](./Button)