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
- When a small amount of extra text information can aide the user.
- Tooltip is not as commonly used on mobile devices.

#### Restrictions:
- `TOOLTIP` cannot take anything other than a short string. 
- Consider using [`MODAL`] or an `alert()`/`continue()` event to display more complex/important information.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id    | string   | null     | The id of the widget used for databinding. |
| label | string     | 'true'   | The text displayed in the tooltip. |

## Examples

###### (*fig. a*)
A [`TOOLTIP`] around an [`ICON`].   
```xml
<FML>
    <CENTER>
        <TEXT size="18" bold="true">Mouse Over or Tap me</TEXT>
        <PAD all="10" />
        <TOOLTIP label="Hello World">
            <ICON icon="mood" size="50" color="amber"/>
        </TOOLTIP>
    </CENTER>
</FML>

```

###### (*img. a*)
![Tooltip Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/tooltip.png)


![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/tooltip-example1.xml?title=Tooltip&nbsp;Example1)

## Other Widgets You May Find Useful:
- [`ICON`](./Icon)

