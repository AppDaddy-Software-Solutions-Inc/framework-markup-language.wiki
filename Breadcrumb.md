## Overview

The [`BREADCRUMB`](./Breadcrumb) widget returns a clickable navigation breadcrumb trail that tracks and displays the pages a user visited in order of visiting. If the [`BREADCRUMB`](./Container) widget is not given a height, it will first expand to its parents height constraint. If no constraint is given, its height will shrink to the fontSize plus default padding, while always expanding to the maximum width its parent will allow.
<br/>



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

<br/>


## Usage
Use `BREADCRUMB` to assist in user navigation in deep navigation stacks when horizontal space is of no concern.

#### Ideals:
- A Direct child of [`HEADER`](./Header).
- Optimized for web/desktop views.

#### Restrictions:
- Breadcrumb text does not wrap with constraints.
- Takes up a lot of horizontal space, consider a [`BUTTON`](./Button)'s `onclick="back()"` event for navigating in vertical layouts.


<br/>
<br/>


## Breadcrumb Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| height          | Int    | null    | The height of the breadcrumb bar, defaults to fit fontSize. |
| color           | String | black   | The Color of the breadcrumb text, takes hex, RGB, and color names. |
| backgroundcolor | String | white   | The Color of the breadcrumb bar, takes hex, RGB, and color names. |
| opacity         | Double | null    | The opacity of the breadcrumb background. |
| fontSize        | Int    | 12      | Future Enhancement. |
| weight          | String | regular | Future Enhancement. |

<br/>
<br/>


## Examples
<br/>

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


<br/>
<br/>
<br/>



### Other Widgets You May Find Useful:
- [Header Widget](./Header)
- [Footer Widget](./Footer)
<br/>
<br/>
<br/>