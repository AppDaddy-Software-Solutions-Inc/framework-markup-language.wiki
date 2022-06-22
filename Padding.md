## Overview

The [`PADDING`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget is used as a final positioning tool to create an offset between itself and its parent or other widgets.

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
-To create space around the edges of its child as an offset or margin after the `gross positioning` widgets have been used.

#### Ideals:
-when widgets are close together or close to borders and cannot be repositioned to the desired accuracy with the primary `layout widgets`.

#### Restrictions:
-Padding should be used as a final fine offsetting tool as it can vary slightly from screen to screen.

-For gross positioning and alignment consider using [ROW] or [COLUMN] with alignment attributes, [CENTER], [POSITIONED], [CONTAINER] or [EXPANDED].

-Will only take one child as its child. Multiple children will be padded in a [COLUMN].

-For general positioning rules you can read the article `here`.


<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id    | String   | null     | The id of the widget used for databinding. |
| All   | Int  | null     | The padding created on all sides of the widgets child. |
| Left   | Int  | null     | The padded space created on the left of the widget. |
| Right   | Int   | null     | The padded space created on the right of the widget. |
| top  | Int   | null     | The padded space created on the top of the widget. |
| bottom  | Int   | null     | The padded space created on the bottom of the widget. |




<br/>
<br/>


## Examples
<br/>

```xml
<TEMPLATE>
    <SHAPE color="yellow">
       <PADDING left="20">
          <CONTAINER width="300" height="300">
	     <ROW valign="center" halign="start">
                <COLUMN valign="center" halign="center">
                    <EXPANDED>
                        <ICON icon="save" color="red"/>
                    </EXPANDED>
                    <EXPANDED>
                        <BUTTON >
			<ICON icon="save" color="green"/>
			</BUTTON>
                    </EXPANDED>
                    <EXPANDED>
                        <BUTTON >
			<ICON icon="save" color="blue"/>
			</BUTTON>
                    </EXPANDED>
                </COLUMN>
	      </ROW>
            </CONTAINER>
	</PADDING>
     </SHAPE>
</TEMPLATE>


```
###### (*fig. a*)
The correct use of PADDING to create an offset margin on the left while maintaining gross alignment of the containers children.

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/PADDING-figa.png)
###### (*img. b*)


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