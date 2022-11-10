## Overview

The [`TABVIEW`](./Tabview) widget creates a tab for each page opened by using a unique `FRAMEWORK` that opens other pages *within* it instead of a new page in the navigation stack.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
  - [Tabview example inside a Splitview opening tabs from a Treeview](#tabview-example-inside-a-splitview-opening-tabs-from-a-treeview)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
When you want to have multiple pages that a user can switch between without having to navigate. This can solve a lot of roadblocks that occur with regular navigation, such as if a user needed to go back they would lose the context of the page they were on- with Tabview they can select the previous tab and then go back to the one they were on without either losing their state.

#### Ideals:
- Avoid navigation situations that are procedural, Tabview does not enforce any navigation order.
- Too many open tabs will be hard to navigate on portrait screened devices. 
- Works well with [`TREEVIEW`](./Treeview) and [`SPLITVIEW`](./Splitview) to create easy to use dashboards like navigation.
- The open() event will trigger the window to open in the `TABVIEW`, if a `TABVIEW` is present in the template and modal is false. 

#### Restrictions:
- `TABVIEW` overrides regular navigation and `open()` [`EVENTS`](./Event) will open the page in a new tab within the `TABVIEW`.
- Having a lot of tabs open will use a lot of system resources.


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id  | string   | null   | The Id of the form used for databinding  |  |
| visible | bool  | true | If the widget is visible | |
| tabbar  | bool   | true   | Whether or not to show the tabs and tab bar  |  |
| tabbutton | bool  | true | Whether or not to show a dropdown of all the tabs in a collapsable popover | |

## Examples
### Tabview example inside a Splitview opening tabs from a Treeview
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


![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/tabview-example1.xml?title=Tabview&nbsp;Example1)

## Other Widgets You May Find Useful:
- [`TREEVIEW`](./Treeview)
- [`SPLITVIEW`](./Splitview)

