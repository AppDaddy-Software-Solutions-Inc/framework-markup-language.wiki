## **&lt;COLORPICKER/>** : [FormField](./FormField)

The **&lt;COLORPICKER/>** widget is a specialized type of [Form Field](./FormField) that opens a color selector dialog (show in example #1 below).

## Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| width   | int / % | 44 | The width of the widget expressed in pixels or as a percentage of its parent. |
| height  | int / % | 44 | The height of the widget expressed in pixels size or as a percentage of its parent. |
| heading | string  | "Color" | The color pickers heading text |
| subheading | string  | "Shade" | The color pickers subheading text |


## Attributes (style)
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| bordercolor | | Theme | The color of the dialog's border | |
| radius | int | 5 | The radius of the border. | |
| border | string | null | "all", "none" | |


## Methods
| Name            | Description |
|-----------------|-------------|
|   show()        | Launches the color selector dialog. |

## Examples

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/colorpicker-example1.xml)

For in-depth examples and full applications, [visit fml.dev](https://fml.dev/)!

## Other Widgets You May Find Useful:
- [Layout Basics](./Layout-Basics)
- [Row](./Row)
- [Column](./Column)
- [Stack](./Stack)