## **&lt;IMAGE/>** : [ViewableWidget](./ViewableWidget)

The &lt;IMAGE/> widget displays an image from a **url**.

Images size themselves to their default size unless a **width** and/or **height** is specified. If **width** and/or **height** is defined, the layout of the image ius based on the **fit* value.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| url             | string  |         | The url the image will be retrieved from. |
| opacity         | int     |         | The opacity of the image. |
| fit             | string  | cover   | The fit of the image within the abvailable or defines space. <br><br>Valid values are: <list><li> **cover** : image covers the screen without distortion</li> <li>**height** : image fits to height and crops width</li> <li>**width** : image fits to width and crops height</li><li>**fill** :</li><li>**contain** :</li><li>**scale** : </li></list> |
| interactive     | bool    | false   | Allows for pinch/pan gestures on mobile and drag/scroll on web & desktop |

## Examples

#### Image with text 

![img](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/image-example1.png)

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

