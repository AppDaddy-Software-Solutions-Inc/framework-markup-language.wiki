## Overview

The [`STACK`](./Stack) widget is a widget that layers(stacks) its children, allowing you to layout children on top of each other such as [`TEXT`](./Text) over an [`IMAGE`](./Image).

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
  - [Attributes](#attributes)
- [Positioned](#positioned)
  - [Attributes](#attributes-1)
- [Examples](#examples)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
To create a widget overlay layout design, see [examples](#examples) below.

#### Ideals:
- When widget(s) need to be overlayed on top of one another with positioning relative to the edges.

#### Restrictions:
- Consider using `ROW` and `COLUMN` with `PADDING` for most layout scenarios that do not require overlay of widgets.
- Widgets in `STACK` can only be positioned with `POSITIONED` or `CENTER`.

### Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id    | string   | null     | The id of the widget used for databinding. |
| visible   | bool     | true   | Setting the widgets visibility. |
| width      | int / %  | 100% | The width of the stack. |
| height       |  Int / % | 100% |  The height of the stack. |
| expand          | bool    | true | If the widget expands to fill its parent, or shrinks to fit its children. |
| shrink          | bool    | false | The reversed bool value of expand. This allows for a simple syntax to override the default of expand (true), instead of `expand=false` putting `shrink` will effectively do the same. |


## Positioned
`POSITIONED`/`POS` Positions widgets a distance from the edge(s) of a `STACK` or offset from the center, can also be used to dictate a `depth` depth to manually describe the order of layers within the parent `STACK`.  

### Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id    | string   | null     | The id of the widget used for databinding. |
| top  | string   | null     | The number of pixels from the top of the `STACK` |
| left  | string   | null     | The number of pixels from the left of the `STACK` |
| right  | string   | null     | The number of pixels from the right of the `STACK` |
| bottom  | string   | null     | The number of pixels from the bottom of the `STACK` |
| xoffset | string   | null     | The amount of offset on the x axis from the center of the `STACK` |
| yoffset  | string   | null     | The amount of offset on the y axis from the center of the `STACK` |
| depth | string   | null     | Override the render order of the widget in the stack. |

> a `depth="2"` will render before a `depth="3"` regardless of the order in the template effectively layering the widget with `depth="3"` overtop.
## Examples
In the below example `STACK` is used to create a custom header which is `POSITIONED` on top of a scrollable profile page prototype. `STACK` is also used to layer widgets over top of the profile picture.

```xml
<FML>
    <STACK>
        <SCROLLER>
            <BOX height="50" width="100%" /> <!-- Add header height as scroller child -->
            <BOX layout="row" color="#DEC396" width="100%" expand="false">
                <STACK height="256" width="256">
                    <BOX expand="false" radius="256">
                        <IMAGE url="resources/images/doge.png" width="256" height="256" rotation="180" />
                    </BOX>
                    <POS top="20" right="20">
                        <BOX color="green" radius="10" width="10" height="10" elevation="1" shadowx="0" shadowy="0" shadowcolor="lightgreen"/>
                    </POS>
                    <POS top="40" right="40">
                        <BOX color="blur" radius="20" expand="false">
                            <ICON icon="edit"/>
                        </BOX>
                    </POS>
                </STACK>
                <PAD all="20" />
                <COL>
                    <TEXT value="Username" size="56" />
                    <TEXT value="Title" size="32"/>
                </COL>
            </BOX>
            <BOX height="300" color="#F9F9F9">
                <TEXT value="About Section"/>
            </BOX>
            <BOX height="200" color="#F1EFEE">
                <TEXT value="Likes and Groups"/>
            </BOX>
            <BOX height="300" color="#F9F9F9">
                <TEXT value="Friends Section"/>
            </BOX>
            <BOX height="1000" color="#F1EFEE">
                <TEXT value="Posts Section"/>
            </BOX>
        </SCROLLER>
        <POS top="0">
            <BOX height="50" width="100%" layout="row" halign="between" valign="center" color="#E9DACA">
                <BUTTON onclick="back()" color="black">
                    <ICON icon="keyboard_arrow_left" />
                </BUTTON>
                <TEXT label="Custom Header" size="24" />
                <POPOVER icon="account_circle" label="Profile">
                    <ITEM label="View" onclick="" />
                    <ITEM label="Edit" onclick="" />
                    <ITEM label="Logout" onclick="" />
                </POPOVER>
            </BOX>
        </POS>
    </STACK>
</FML>
```
![Stack Example](https://fml.dev/assets/images/docs/stack.png)

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/stack-example1.xml&amp;title=Stack&nbsp;Example1)

## Other Widgets You May Find Useful:
- [Layout Basics](./Layout-Basics)
- [`CENTER`](./Center)
- [`BOX`](./Box)

