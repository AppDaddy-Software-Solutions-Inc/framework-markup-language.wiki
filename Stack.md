## Stack :: [Box](./Box)

The [`STACK`](./Stack) widget is a widget that layers(stacks) its children, allowing you to layout children on top of each other such as [`TEXT`](./Text) over an [`IMAGE`](./Image).

## Usage
A [`<ROW/>`](./Row) is best used to position multiple children in a horizontal orientation for layout purposes. 

#### Restrictions:
- Consider using `ROW` and `COLUMN` for most layout scenarios that do not require overlay of widgets.
- Widgets inside of a `STACK` are positioned using the [`POSITIONED`](./Positioned) widget.

## Attributes :: [Box](./Box)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| expand          | bool   | true | If the widget expands to fill its parent, or shrinks to fit its children. |
| layout          | string | stack | Fixed override on Box. Cannot be changed |

## Properties :: [Box](./Box)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|

## Events :: [Box](./Box)
| Name            | Default | Description |
|-----------------|---------|-------------|

## Methods :: [Box](./Box)
| Name            | Type   | Description |
|-----------------|--------|-------------|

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
![Stack Example](https://fml.dev/images/docs/stack.png)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/stack-example1.xml)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/row-example1.xml)

## Other Widgets You May Find Useful:
- [Layout Basics](./Layout-Basics)
- [Box](./Box)
- [Column](./Column)
- [Row](./Row)


## Positioned
`POSITIONED`/`POS` Positions widgets a distance from the edge(s) of a `STACK` or offset from the center, can also be used to dictate a `depth` depth to manually describe the order of layers within the parent `STACK`.  

### Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| top  | int   | null     | The number of pixels from the top of the `STACK` |
| left  | int   | null     | The number of pixels from the left of the `STACK` |
| right  | int   | null     | The number of pixels from the right of the `STACK` |
| bottom  | int   | null     | The number of pixels from the bottom of the `STACK` |
| xoffset | int   | null     | The amount of offset on the x axis from the center of the `STACK` |
| yoffset  | int   | null     | The amount of offset on the y axis from the center of the `STACK` |
| depth | int   | null     | Override the render order of the widget in the stack. |

> a `depth="2"` will render before a `depth="3"` regardless of the order in the template effectively layering the widget with `depth="3"` overtop.