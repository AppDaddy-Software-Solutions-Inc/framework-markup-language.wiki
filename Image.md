## Overview

The [`IMAGE`](./Image) widget displays an image from a `url`.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
    - [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
    - [Image with text](#image-with-text)
    - [Image Fit](#image-fit)
    - [Image Rotation](#image-rotation)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)


#### Restrictions:
-If an `IMAGE`'s `fit` is set to height or width it will override the opposing value when trying to set its size.
-`IMAGE` will size to its actual size by default, it will not expand to its parent but it will shrink to fit rather than overflow.
-The `IMAGE` once loaded will remain in memory until the application reloads.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id    | string   | null     | The id of the widget used for databinding. |
| url | string  | null  | The url the image will be retrieved from. |
| opacity | int | null | The opacity of the image. |
| width | int/% | null | The width of the image. |
| height | int/%  | null | The height of the image. |
| rotation| int, +/-360°  | 0 | The rotation of the image. |
| fit | string  | 'cover'   | The fit of the image. 'cover', 'height', 'width', 'fill', 'contain', 'scale', 'none'|
| interactive | bool | false | Allows for pinch/pan gestures on mobile and drag/scroll on web & desktop |

## Examples

#### Image with text 
```xml
<FML>
    <BOX layout="stack" width="256" height="256">
        <IMAGE url="resources/images/doge.png" width="256" height="256" />
        <POS bottom="10" left="110">
            <TEXT value="**woof**" />
        </POS>
    </BOX>
</FML>
```

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/image-example1.xml?title=Image&nbsp;Example1)

![Image w/ Text](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/image.png)

#### Image Fit
Graphic result of different `fit` attribute values 
![Image Fit](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/image-fit.png)

#### Image Rotation
```xml
<FML>
    <BOX height="512" width="512" radius="30">
        <VAR id="val" value="=round(({angleslider}), 2)" />
        <STACK height="512" width="512">
            <IMAGE url="resources/images/gauge.png" />
            <IMAGE url="resources/images/needle.png" rotation="{val}"/>
            <POSITION bottom="0">
                <SLIDER id="angleslider" color="orange" minimum="-120" maximum="120" divisions="60" range="false" value="0" width="512" />
            </POSITION>
            <POSITION bottom="75" left="220">
                <TEXT value="{val}°" color="white" size="32" bold="true" />
            </POSITION>
            <POSITION bottom="40" left="20">
                <TEXT value="Adjust the slider to rotate the needle image" color="white" shadowcolor="black" elevation="3" size="24" />
            </POSITION>
        </STACK>
    </BOX>
</FML>
```

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/image-example2.xml?title=Image&nbsp;Example2)

![Image Rotation](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/image-rotate.gif)

## Other Widgets You May Find Useful:
- [`BOX`](./Box)
- [`LINK`](./Link)
- [`STACK`](./Stack)
- [`TEXT`](./Text)

