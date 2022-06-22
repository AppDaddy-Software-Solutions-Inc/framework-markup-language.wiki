## Overview

The [`STACK`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget creates an expanded area that stacks its children, which can be positioned with other children or with [`POSITIONED`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Positioned).

<br/>



#### Table Of Contents

- [Overview](#overview)
		- [Table Of Contents](#table-of-contents)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
-To create an overlay of widgets.

#### Ideals:
-When items are needed to be stacked on top of eachother.

-When items need small adjustments over a full screen are.

#### Restrictions:
-Consider using [`ROW`] and [`COLUMN`] with [`PADDING`] for most layout scenarios that do not require overlay of widgets.

-Widgets in [`STACK`] can only be positioned with [`POSITIONED`].


<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id    | String   | null     | The id of the widget used for databinding. |


<br/>
<br/>


## Examples
<br/>

```xml
<SHAPE width="100%" color="blue" height="50">
    <STACK>
        <POSITIONED bottom="0.0" right="25.0">
            <TOOLTIP text ="refresh page">
                <BUTTON onclick="fire('ITEM')" color="transparent">
                    <ICON color="black" icon="refresh" size="25"/>
                </BUTTON>
            </TOOLTIP>
        </POSITIONED>

        <POSITIONED bottom="0.0" right="100.0">
            <TOOLTIP text ="delete qualifier">
                <BUTTON onclick="complete('TABLE');" enabled='{TABLE.dirty}'>
                    <ICON icon="delete" color="eval('{TABLE.dirty}'=='true'?'red':'grey')"/>
                </BUTTON>
            </TOOLTIP>
        </POSITIONED>
    </STACK>
</SHAPE>

```
###### (*fig. a*)
A link navigating to an internal `url`, openining the page as a part of the current stack.   

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/STACK-figa.png)
###### (*img. a*)


<br/>
<br/>
<br/>



### Other Widgets You May Find Useful:
- [Positioned Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Positioned)
- [Button Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Button)
- [Shape Widgets](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Shape)
<br/>
<br/>
<br/>