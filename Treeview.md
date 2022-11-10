## Overview

The [`TREE`](./Tree) widget creates a nestable list of clickable `NODE` links. 

#### Table of Contents

- [Overview](#overview)
    - [Table of Contents](#table-of-contents)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Treeview and Node Attributes](#treeview-and-node-attributes)
- [Node Exclusive Attributes](#node-exclusive-attributes)
- [Examples](#examples)
  - [Treeview example inside a Splitview opening tabs within a Tabview](#treeview-example-inside-a-splitview-opening-tabs-within-a-tabview)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
- Treeviews are best suited for displaying, compacting and organizing many static route destinations / complex navigation paths.

#### Ideals:
- As navigation aide for the user.
- As a nested informational panel/display. 
- Allows for condensing maybe options as well as expanding multiple options at once, a key difference between `TREEVIEW` and a collapsible `LIST` is that a collapsed list closes the open section when opening a new section.

#### Restrictions:
- `TREEVIEW` may only contain `NODE`s as direct children.
- `NODE`s can only be a child of a `TREEVIEW` or nested in another `NODE`
- Attributes on `TREE` will cascade their values down each `NODE` in the `TREE` unless overridden.
- If not using nested `NODE`s in the `TREEVIEW` use a `LIST` widget instead.
- `TREEVIEW` is only intended to provide text and/or an icon to be clicked/tapped, for more customization use a `LIST`.

## Treeview and Node Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id  | string   | null   | The Id of the form used for databinding.  | . |
| visible | bool  | true | If the widget is visible.| |
| expandedicon | string | null | The icon on `NODE`(s) if expanded == true.| |
| icon | string | null | The icon on `NODE`(s) if expanded == false. | |
| color | string | true | The color of each `icon` and `expandedicon`.| |

## Node Exclusive Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| label | string | null | The label on the node | ✔️ |
| onclick | string | null | The [Events](./event) to be executed | ✔️ |
| expanded | bool  | false | If the widget should be initially expanded or not| |

## Examples
### Treeview example inside a Splitview opening tabs within a Tabview
```xml
<FML>
    <SPLITVIEW width="230">
        <VIEW>
            <TREEVIEW icon="keyboard_arrow_right" expandedicon="keyboard_arrow_down">
                <NODE label="Information Components" expanded="true">
                    <NODE label="Text Attributes" >
                        <NODE label="Demo All Text" onclick="open('/resources/demo/demo-text.xml?title=Text')" />
                        <NODE label="Markdown" onclick="" />
                        <NODE label="Font" onclick="" />
                        <NODE label="Style" onclick="" />
                    </NODE>
                    <NODE label="Tooltip" onclick="open('/resources/demo/demo-tooltip.xml?title=Tooltip')" />
                </NODE>
                <NODE label="Input Types" expanded="true">
                    <NODE label="Input" onclick="open('/resources/demo/demo-input.xml?title=Input')" />
                </NODE>
            </TREEVIEW>
        </VIEW>

        <VIEW>
            <BOX>
                <TABVIEW id="tv" tabbutton="true" tabbar="true" />
            </BOX>
        </VIEW>
    </SPLITVIEW>
</FML>
```

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/treeview-tabview.png)

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/treeview-example1.xml?title=Treeview&nbsp;Example1)

## Other Widgets You May Find Useful:
- [`LIST`](./List)
- [`TABVIEW`](./Tabview)
- [`SPLITVIEW`](./Splitview)

