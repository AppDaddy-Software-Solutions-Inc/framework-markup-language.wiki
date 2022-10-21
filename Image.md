## Overview

The [`IMAGE`](./Image) widget displays an image from a `url`.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
-To display an image.

#### Ideals:
-When an image or custom graphic is needed.

#### Restrictions:
-If an image `fit` is set to height or width it will override the opposing value when trying to set its size.

-`Opacity` is very inefficient in its current configuration on web.

-[`IMAGE`] will size to its imported size by default.

-The [`IMAGE`] once loaded will remain in memory until the application reloads.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id    | string   | null     | The id of the widget used for databinding. |
| url | string  | null  | The url the image will be retrieved from. |
| Opacity | int | null | The opacity of the image. |
| Width | int/% | null | The width of the image. |
| Height | int/%  | null | The height of the image. |
| Rotation| int, +/-360°  | 0 | The rotation of the image. |
| Fit | string  | 'cover'   | The fit of the image. 'cover', 'height', 'width', 'fill', 'contain', 'scale', 'none'|
| interactive | bool | false | Allows for zoom/pan/rotate gestures on mobile |

## Examples

```xml
<TEMPLATE>

	<PADDING all="20">
		<IMAGE opacity="0.5" fit="height" height="150" url="background.png"/>
	</PADDING>

</TEMPLATE>

```
###### (*fig. a*)
An [`IMAGE`] with a set `height` and a `fit` that compliments it.   

## Other Widgets You May Find Useful:
- [`BOX`](./Box)

