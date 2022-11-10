## Overview

The [`TOOLTIP`](./Tooltip) wraps widget(s) and creates a mouseover area around it. This area when hovered brings up a `TOOLTIP` box that is configurable with text.

#### Table of Contents

- [Overview](#overview)
    - [Table of Contents](#table-of-contents)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
- To display text based information about an element when tapped or hovered over.

#### Ideals:
- When a small amount of extra text information can aide the user on WEB.

#### Restrictions:
- `TOOLTIP` cannot take anything other than a string, and requires in-template formatting to display line breaks. Consider using [`MODAL`] or an `alert()`/`continue()` event to display more complex or important information.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id    | string   | null     | The id of the widget used for databinding. |
| label | string     | 'true'   | The text displayed in the tooltip. |

## Examples

###### (*fig. a*)
A multiline [`TOOLTIP`] around an [`ICON`].   
```xml
<TEMPLATE>
    <BOX width="300" height="300">
        <CENTER>
            <TOOLTIP label="Hello
Nice
World">
                    <ICON icon="save" size="50" color="red"/>
            </TOOLTIP>
        </CENTER>
    </BOX>
</TEMPLATE>

```

###### (*img. a*)
![Tooltip Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/TOOLTIP-figa.png)


![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/tooltip-example1.xml?title=Tooltip&nbsp;Example1)

## Other Widgets You May Find Useful:
- [`ICON`](./Icon)

