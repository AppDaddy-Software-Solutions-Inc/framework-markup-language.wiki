## Overview

The [`ICON`](./Icon) widget creates an [`ICON`](./Icon) from the [`flutter icons library`](https://api.flutter.dev/flutter/material/Icons-class.html).
#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
-To display a simple graphic Icon for visual UI.

#### Ideals:
-When a simple image is needed to convey data or a function.

#### Restrictions:
-The [`ICON`](./Icon) can only be monochrome and is limited to the built in library. Consider [`IMAGE`](./Image) for more detailed graphics.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id   | string   | null   | The id of the widget used for databinding. |
| visible | bool   | true  | Whether or not the widget is visible. |
| icon | string  | null  | The name of the [`ICON`] that will be displayed. |
| size  | int/%  | 20 | The size of the widget/the sized percent of its closest sized parent. |
| color  | string/Hex | 'blue' |  The color name or hex value of the [`ICON`]. |
| opacity | int | 1.0 |  The opacity value of the [`ICON`]. Can also be included in the hex value of `Color`. |
| rotation| double | 0.0 |  The roation of the [`ICON`] in degrees. |

## Examples

###### (*fig. a*)
An [`ICON`](./Icon) inside of a [`BUTTON`](./Button). 
```xml
<FML>
    <CENTER>
        <BUTTON onclick="toast('Saved')">
            <ICON icon="save" color="blue" size="64"/>
        </BUTTON>
    </CENTER>
</FML>
```  

###### (*img. a*)
![Icon Example](https://fml.dev/assets/images/docs/ICON-figa.png)

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/icon-example1.xml&amp;title=Icon&nbsp;Example1)
## Other Widgets You May Find Useful:
- [`BUTTON`](./Button)
- [`TOOLTIP`](./Tooltip)

