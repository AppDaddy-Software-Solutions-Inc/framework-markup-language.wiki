## Overview

The [`BREADCRUMB`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Breadcrumb-Widget) widget returns a clickable navigation breadcrumb trail that tracks and displays the pages a user visited in order of visiting. If the [`BREADCRUMB`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget is not given a height, it will first expand to its parents height constraint. If no constraint is given, its height will shrink to the fontSize plus default padding, while always expanding to the maximum width its parent will allow.
<br/>



#### Table Of Contents

- [Breadcrumb Attributes](#breadcrumbattributes)
- [Usage](#Usage)
  - [Ideals](#ideals)
  - [Restrictions](#restrictions)
- [Examples](#examples) 
  - [fig. a](#figa) 
  - [img. a](#imga) 
  - [fig. b](#figb)
  - [img. b](#imgb)

<br/>


## Usage
Use ['BREADCRUMB'] to assist in user navigation when screen space isn't a concern.

#### Ideals:
- A Direct child of ['HEADER'].
- Optimized for web views.

#### Restrictions:
- Text does not wrap with constraints.
- Difficult for user and size in mobile applications, consider the ['back'] action paired with a ['BUTTON'].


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
<TEMPLATE>
    <BREADCRUMB backgroundcolor="red"></BREADCRUMB>
</TEMPLATE>
```
###### (*fig. a*)

![Breadcrumb Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/BREADCRUMB-figa.png)
###### (*img. a*)

['BREADCRUMB'] within a parent that imposes constraints, stretching the breadcrumb
```xml
<TEMPLATE>
    <CARD width="600" height="300" color="blue">
        <BREADCRUMB backgroundcolor="red"></BREADCRUMB>
    </CARD>
</TEMPLATE>
```
###### (*fig. b*)


![BREADCRUMB Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/BREADCRUMB-figb.png)
###### (*img. b*)


<br/>
<br/>
<br/>



### Other Widgets You May Find Useful:
- [Header Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Header)
- [Footer Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Footer)
<br/>
<br/>
<br/>