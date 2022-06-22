## Overview

The [`ICON`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget creates an [`ICON`] from either the `flutter icon library`() or the [`CORE`] custom icons.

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
-To display a simple graphic for visual UI.

#### Ideals:
-When a simple image is needed to convey data or a function.

#### Restrictions:
-The [`ICON`] can only be monochrome and is limited to the built in library. Consider [`IMAGE`] for more detailed graphics.


<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id   | String   | null   | The id of the widget used for databinding. |
| Visible | Bool   | 'true'   | Whether or not the widget is visible. |
| Icon | String  | null  | The name of the [`ICON`] that will be displayed. |
| Size  | int/%  | '20' | The size of the widget/the sized percent of its closest sized parent. |
| Color  | String/Hex | 'blue' |  The color name or hex value of the [`ICON`]. |
| Opacity | int | 1.0 |  The opacity value of the [`ICON`]. Can also be included in the hex value of `Color`. |


<br/>
<br/>


## Examples
<br/>

```xml

```
###### (*fig. a*)
An [`ICON`] inside of a [`BUTTON`].   

<br/>
<br/>

![INPUT Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/ICON-figa.png)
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