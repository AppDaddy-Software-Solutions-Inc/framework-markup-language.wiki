## Overview

The `FOOTER` widget is a specialized type of `STACK` that is a direct child of `TEMPLATE`. `FOOTER` will always be positioned at the bottom of the page.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
- Adds a footer containing widget that is permanently affixed to the bottom of the page regardless of scroll offset.

#### Ideals:
- If your footer is static but is used on many templates consider using an [`INCLUDE`](./Include) to avoid duplicate template code
- Put the most universal and important features of an app within the footer, such as a navigation bar 

#### Restrictions:
- `FOOTER` will not paint if it is not a direct child of the `TEMPLATE`
- `FOOTER` is wraps its children with `STACK` not (the more common) `COLUMN` 

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id    | string   | null     | The id of the widget used for databinding. |
| visible  | bool   | true     | The number of pixels from the top of the STACK's parent. |
| color | color   | null     | The color of the widgets background. |
| height | int   | int  | The height of the widget . |

## Examples

```xml
<FML>
    <FOOTER height="33" color="#272727">
        <ROW center="true">
            <BUTTON onclick="" value="Home" color="white" type="outlined"/>
            <BUTTON onclick="" value="Camera" color="white"/>
            <BUTTON onclick="" value="Form" color="white"/>
            <BUTTON onclick="" value="Profile" color="white"/>
        </ROW>
    </FOOTER>

    <SCROLLER>
        <BOX center="true" color="#E4E4E4" height="60%">
            <TEXT style="h6"> Section 1 </TEXT>
        </BOX>
        <BOX center="true" color="#EFEFEF" height="60%">
            <TEXT style="h6"> Section 2 </TEXT>
        </BOX>
    </SCROLLER>
</FML>
``` 

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/footer.png)

## Other Widgets You May Find Useful:
- [BREADCRUMB](./Breadcrumb)
- [HEADER](./Header)
- [IMAGE](./Image)
- [IMAGE](./Image)
- [STACK](./Stack)
- [TEXT](./Text)

