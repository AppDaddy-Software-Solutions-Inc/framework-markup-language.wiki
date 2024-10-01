## **&lt;HEADER/>** : [**&lt;BOX/>**](./Box)

The `HEADER` widget is a specialized type of `STACK` that is a direct child of `TEMPLATE`. `HEADER` will always be positioned at the top of the page.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes :: VisibleWidget (inherited attributes)](#attributes--visiblewidget-inherited-attributes)
- [Examples](#examples)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
- Adds a header containing widget that is permanently affixed to the top of the page regardless of scroll offset.

#### Ideals:
- If your header is static but is used on many templates consider using an [`INCLUDE`](./Include) to avoid duplicate template code
- Put the most universal and important features of an app within the header 

#### Restrictions:
- `HEADER` will not paint if it is not a direct child of the `TEMPLATE`
- `HEADER` is wraps its children with `STACK` not (the more common) `COLUMN` 

## Attributes :: [VisibleWidget](./VisibleWidget) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id    | string   | null     | The id of the widget used for databinding. |
| visible  | bool   | true     | The number of pixels from the top of the STACK's parent. |
| color | color   | null     | The color of the widgets background. |
| minheight | int   | int  | The minimum height of the widget when it collapses on scroll. |
| maxheight | int   | null     | The maximum height the widget will start out as. |

## Examples

```xml
<FML>
    <HEADER minheight="30" maxheight="100" color="#272727">
        <BOX center="true">
            <TEXT style="h4" color="white">
                Header Title
            </TEXT>
        </BOX>
        <POSITIONED bottom="0" left="2">
            <BUTTON onclick="back()" size="20">
                <ICON icon="arrow_back" color="white" size="20"/>
            </BUTTON>
        </POSITIONED>
        <POSITIONED bottom="5" left="40">
            <BREADCRUMB height="20" color="white" />
        </POSITIONED>
    </HEADER>

    <SCROLLER>
        <BOX center="true" color="#E4E4E4">
            <TEXT style="h6"> Section 1 </TEXT>
        </BOX>
        <BOX center="true" color="#EFEFEF">
            <TEXT style="h6"> Section 2 </TEXT>
        </BOX>
    </SCROLLER>
</FML>
``` 

![Example](https://fml.dev/images/docs/header.gif)

## Other Widgets You May Find Useful:
- [BREADCRUMB](./Breadcrumb)
- [FOOTER](./Footer)
- [IMAGE](./Image)
- [IMAGE](./Image)
- [STACK](./Stack)
- [TEXT](./Text)

