## **&lt;COLORPICKER/>** : [FormField](./FormField)

The **&lt;COLORPICKER/>** widget is a specialized widget used to display a color selector dialog (*example #1*).

## Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| value | | string | The color picker [**color**](Colors) at start or as selected. | |
| width   | int / % | 44 | The width of the dialog expressed in pixels or as a percentage of its parent. |
| height  | int / % | 44 | The height of the dialog expressed in pixels size or as a percentage of its parent. |
| heading | string  | Color | The dialog heading text |
| subheading | string  | Shade | The dislog subheading text |
| border | string | all | <b>all</b>, <b>none</b> | |
| bordercolor | | Theme | The [**color**](Colors) of the border | |
| radius | int | 5 | The radius of the border. | |

## Methods
| Name            | Description |
|-----------------|-------------|
|   show()        | Launches the color selector dialog. |

## Examples

```
<COLORPICKER id="cp1" value="red" heading="Choose a Color" subheading="Choose a Shade"/>    
<LINK onclick="cp1.start()">
  <ICON icon="palette_sharp" color="{cp1}" type="outline" size="100"/>
</LINK>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/colorpicker-example1.xml)

For in-depth examples and full applications, [visit fml.dev](https://fml.dev/)!

## Other Widgets You May Find Useful:
- [Layout Basics](./Layout-Basics)
- [Row](./Row)
- [Column](./Column)
- [Stack](./Stack)