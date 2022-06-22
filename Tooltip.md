## Overview

The [`TOOLTIP`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) wraps another widget and creates a mouseover area around it. This area when hovered brings up a [`TOOLTIP`] box that is configurable with text.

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
-To display text based information about an individual element in web.

#### Ideals:
-When a small amount of extra text information can aide the user on WEB.

#### Restrictions:
-[`TOOLTIP`] cannot take anything other than text, and requires in-template formatting to display line breaks. Consider using [`MODAL`] or an `alert()`/`continue()` event to display more complex or important information.


<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id    | String   | null     | The id of the widget used for databinding. |
| Label | String     | 'true'   | The text displayed in the tooltip. |


<br/>
<br/>


## Examples
<br/>

```xml
<TEMPLATE>
    <CARD width="300" height="300">
        <CENTER>
            <TOOLTIP label="Hello
Nice
World">
                    <ICON icon="save" size="50" color="red"/>
            </TOOLTIP>
        </CENTER>
    </CARD>
</TEMPLATE>

```
###### (*fig. a*)
A multiline [`TOOLTIP`] around an [`ICON`].   

<br/>
<br/>

![INPUT Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/TOOLTIP-figa.png)
###### (*img. a*)


<br/>
<br/>
<br/>



### Other Widgets You May Find Useful:
- [Locations Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget)
- [Databroker Widget]()
- [Framework Widgets](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Framework-Wrapped-Widgets)
<br/>
<br/>
<br/>