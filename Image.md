## Overview

The [`IMAGE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget displays an image from a `url`.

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
-To display an image.

#### Ideals:
-When an image or custom graphic is needed.

#### Restrictions:
-If an image `fit` is set to height or width it will override the opposing value when trying to set its size.

-`Opacity` is very inefficient in its current configuration on web.

-[`IMAGE`] will size to its imported size by default.

-The [`IMAGE`] once loaded will remain in memory until the application reloads.


<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id    | String   | null     | The id of the widget used for databinding. |
| url | String  | null  | The url the image will be retrieved from. |
| Opacity | Int | null | The opacity of the image. |
| Width | Int/% | null | The width of the image. |
| Height | Int/%  | null | The height of the image. |
| Rotation| Int, +/-360°  | 0 | The rotation of the image. |
| Fit | String  | 'cover'   | The fit of the image. 'cover', 'height', 'width', 'fill', 'contain', 'scale', 'none'|
| Interactive | Bool | false | Allows for zoom/pan/rotate gestures on mobile |


<br/>
<br/>


## Examples
<br/>

```xml
<TEMPLATE>

	<PADDING all="20">
		<IMAGE opacity="0.5" fit="height" height="150" url="background.png"/>
	</PADDING>

</TEMPLATE>

```
###### (*fig. a*)
An [`IMAGE`] with a set `height` and a `fit` that compliments it.   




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