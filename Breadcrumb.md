## Overview

The [`BREADCRUMB`](./Breadcrumb) widget returns a clickable navigation breadcrumb trail that sequentially displays the history of pages navigated to. 
#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Breadcrumb Attributes](#breadcrumb-attributes)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
        - [(*fig. b*)](#fig-b)
        - [(*img. b*)](#img-b)
  - [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
Use `BREADCRUMB` to assist in user navigation and navigation stack awareness.

#### Ideals:
- A Direct child of [`HEADER`](./Header) or placed near the top of the page.
- Optimized for web/desktop views.
- Use within navigation stacks that don't go very deep but have many options which the user may want to navigate back to specific parts of their stack.
- Use where the navigation history may be relevant to the user.
#### Restrictions:
- Breadcrumb text does not wrap.
- Takes up a lot of horizontal space, consider a [`BUTTON`](./Button)'s `onclick="back()"` event for navigating in vertical layouts.

## Breadcrumb Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| height          | Int    | 25      | The height of the breadcrumb bar |
| color           | String | black   | The Color of the breadcrumb text, takes hex, RGB, and color names. |
| backgroundcolor | String | white   | The Color of the breadcrumb bar, takes hex, RGB, and color names. |
| opacity         | Double | null    | The opacity of the breadcrumb background. |

## Examples

The default behavior of breadcrumb.

```xml
<FMLTEMPLATE>
    <HEADER>
        <BREADCRUMB />
    </HEADER>
</FMLTEMPLATE>
```
###### (*fig. a*)

![Breadcrumb Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/BREADCRUMB-figa.png)
###### (*img. a*)

`BREADCRUMB` within a parent that imposes constraints, stretching the breadcrumb
```xml
<TEMPLATE>
    <CARD width="600" height="300" color="blue">
        <BREADCRUMB backgroundcolor="red"></BREADCRUMB>
    </CARD>
</TEMPLATE>
```
###### (*fig. b*)

![BREADCRUMB Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/BREADCRUMB-figb.png)
###### (*img. b*)

### Other Widgets You May Find Useful:
- [Header Widget](./Header)
- [Footer Widget](./Footer)

