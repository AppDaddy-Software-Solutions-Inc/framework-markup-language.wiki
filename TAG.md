## **&lt;TAG/>** : [Widget](./Widget)

The &lt;TAG/> widget is used exclusively by the [&lt;TYPEAHEAD/>](./Typeahead) widget and is defined as a child of the controls [&lt;OPTION/>](./Options). 

&lt;TAG/>'s are used during the [&lt;TYPEAHEAD/>](./Typeahead) search operation to determine if the option matches the criteria specified. 

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| type            | string | contains | Specifies the comparison method to use when comparing the [&lt;OPTION/>](./Options)'s value to the value typed by the user. Must be one of **contains**, **startswith**, **endwith**, **equal** or **keyword**. |
| value           | string |         | The **value** used in the comparison. Normally this is value [bound](./DataBinding) to teh parents **data** property.
| ignorecase | boolean | true        | If the comparison is case sensitive |

## Examples

###### Example #1 : a typeahead with tags which match on month number or month staring with the letters typed in.

```xml
 <TYPEAHEAD id="monthselector" data="MONTHS">
  <OPTION value="{data.month}" label="{data.month}">
    <TAG value="{data.num}"/>
    <TAG value="{data.month}" type="startswith"/>
   </OPTION>                
  </TYPEAHEAD>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/typeahead-example1.xml)

## Other Widgets You May Find Useful:
- [&lt;OPTION/>](./Option)
- [&lt;TYPEAHEAD/>](./Typeahead)