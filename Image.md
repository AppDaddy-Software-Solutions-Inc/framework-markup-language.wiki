## **&lt;IMAGE/>** : [ViewableWidget](./ViewableWidget)

The [`IMAGE`](./Image) widget displays an image from a `url`.


#### Restrictions:
- If an `IMAGE`'s `fit` is set to height or width it will override the opposing value when trying to set its size.
-`IMAGE` will size to its actual size by default, it will not expand to its parent but it will shrink to fit rather than overflow.
- The `IMAGE` once loaded will remain in memory until the application reloads.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| url | string  | null  | The url the image will be retrieved from. |
| opacity | int | null | The opacity of the image. |
| fit | string  | cover   | The fit of the image. <b>'cover', 'height', 'width', 'fill', 'contain', 'scale', 'none' </b>|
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

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/image-example1.xml)

![Image w/ Text](https://fml.dev/images/docs/image.png)

#### Image Fit
Graphic result of different `fit` attribute values 
![Image Fit](https://fml.dev/images/docs/image-fit.png)

#### Image Rotation
```xml
<FML title="IMAGE (example2)" linkable="true">

    <SCROLLER>
        <BOX center="true">
            <BOX height="300" width="300" radius="30">
                <VAR id="angle" value="=round({angleslider}, 2)" />
                <STACK height="300" width="300">
                    <IMAGE url="https://pad.fml.dev/images/gauge.png?v=1234" />
                    <POSITION bottom="80" left="100">
                        <BOX height="40" width="100" color="#000000" />
                    </POSITION>
                    <POSITION bottom="0">
                        <BOX height="80" width="300" color="#AF1D1D1D,#000000" start="top" end="bottom"/>
                    </POSITION>
                    <IMAGE url="https://pad.fml.dev/images/needle.png" rotation="{angle}"/>
                    <POSITION bottom="0">
                        <SLIDER id="angleslider" color="orange" minimum="-120" maximum="120" divisions="60" range="false" value="0" width="300" />
                    </POSITION>
                    <POSITION bottom="58" left="90">
                        <TEXT value="{angle} degrees" color="white" size="24" bold="true" />
                    </POSITION>
                    <POSITION bottom="40" left="40">
                        <TEXT value="Slide to rotate the needle image" color="white" shadowcolor="black" elevation="3" size="16" />
                    </POSITION>
                </STACK>
            </BOX>
        </BOX>
    </SCROLLER>


</FML>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/image-example2.xml&amp;title=Image&nbsp;Example2)

![Image Rotation](https://fml.dev/images/docs/image-rotate.gif)

## Other Widgets You May Find Useful:
- [`BOX`](./Box)
- [`LINK`](./Link)
- [`STACK`](./Stack)
- [`TEXT`](./Text)

