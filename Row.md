## Row :: [Box](./Box)

The [<ROW/>](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row) widget lays out its children horizontally. [<ROW/>](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row), like [<COLUMN/>](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Column), has specialized alignment properties on its main-axis and can be sized. When not given a width, the row will grow to its parents size in the X direction, and shrink to its largest child in the Y direction.

## Usage
A [`<ROW/>`](./Row) is best used to position multiple children in a horizontal orientation for layout purposes. 

#### Restrictions:
- The specialized alignment properties will only work on the horizontal axis, consider using a [`COLUMN`](./Column) for vertical layouts.

## Attributes :: [Box](./Box)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| expand          | bool   | true | If the widget expands to fill its parent, or shrinks to fit its children. |
| layout          | string | row     | Fixed override on Box. Cannot be changed |

## Properties :: [Box](./Box)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|

## Events :: [Box](./Box)
| Name            | Default | Description |
|-----------------|---------|-------------|

## Methods :: [Box](./Box)
| Name            | Type   | Description |
|-----------------|--------|-------------|

> For in-depth alignment details see, [Layout Basics](./Layout-Basics)
## Examples

### Row example
```xml
<FML>
    <BOX layout="column" width="100%" color="#EEEEEE">
        <ROW halign="between" valign="center">
            <BUTTON onclick="back()" label="Go Back" color="black">
                <ICON icon="keyboard_arrow_left" />
            </BUTTON>
            <TEXT label="Page Title" size="24" />
            <ROW expand="false" valign="center">
                <INPUT width="100" hint="Search" />
                <ICON icon="search" />
            </ROW>
        </ROW>
    </BOX>
</FML>
```
![Row](https://fml.dev/images/docs/row.png)

### Row with `wrap="true"`

*When `wrap="true"` the row tries to put as much as it can in the row then creates wraps below doing the same, only the last wrap will follow alignment, the rest will just align to the start of the main axis*

```xml
<FML>
    <BOX expand="false" width="100%" maxwidth="500" color="bluegrey">
        <ROW halign="evenly" wrap="true">
            <BOX width="100" height="28" color="amber" center="true">
                <TEXT>Hey Hi Hello</TEXT>    
            </BOX>
            <ICON icon="waving_hand" color="orange" />
            <BOX width="100" height="28" color="amber" center="true">
                <TEXT>Hey Hi Hello</TEXT>    
            </BOX>
            <ICON icon="waving_hand" color="orange" />
            <BOX width="100" height="28" color="amber" center="true">
                <TEXT>Hey Hi Hello</TEXT>    
            </BOX>
            <ICON icon="waving_hand" color="orange" />
            <BOX width="100" height="28" color="amber" center="true">
                <TEXT>Hey Hi Hello</TEXT>    
            </BOX>
            <ICON icon="waving_hand" color="orange" />
            <BOX width="100" height="28" color="amber" center="true">
                <TEXT>Hey Hi Hello</TEXT>    
            </BOX>
            <ICON icon="waving_hand" color="orange" />
            <BOX width="100" height="28" color="amber" center="true">
                <TEXT>Hey Hi Hello</TEXT>    
            </BOX>
            <ICON icon="waving_hand" color="orange" />
            <BOX width="100" height="28" color="amber" center="true">
                <TEXT>Hey Hi Hello</TEXT>    
            </BOX>
            <ICON icon="waving_hand" color="orange" />
        </ROW>
    </BOX>
</FML>
```
![Row](https://fml.dev/images/docs/row.gif)
<!-- ![Wrapping Row](https://fml.dev/images/docs/row-wrap.png) -->


![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/row-example1.xml)

## Other Widgets You May Find Useful:
- [Layout Basics](./Layout-Basics)
- [Box](./Box)
- [Column](./Column)
- [Stack](./Stack)

