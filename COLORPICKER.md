## **&lt;COLORPICKER/>** : [FormField](./FormField)

The **&lt;COLORPICKER/>** widget is a specialized widget used to display a color selector dialog (*example #1*).

## Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| value | | string | The initial [**color**](Colors) or picked [**color**](Colors) | |
| width   | int | 44 | The width of each individual color swatch in the dialog |
| height  | int | 44 | The height of each individual color swatch in the dialog |
| heading | string  | Color | The dialog heading text |
| subheading | string  | Shade | The dislog subheading text |

## Methods
| Name            | Description |
|-----------------|-------------|
|   show()        | Launches the color selector dialog. |

## Examples

###### Example #1: a simple color picker with a button to open it

```
<COLORPICKER id="cp1" value="red" heading="Choose a Color" subheading="Choose a Shade"/>    

<BUTTON onclick="cp1.show()" type="outlined">
  <ICON icon="palette_sharp" color="{cp1}" size="100"/>
</BUTTON>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/colorpicker-example1.xml)

## Other Widgets You May Find Useful:
- [&lt;DATEPICKER/>](./DatePicker)
- [color](./Colors)
