## **&lt;OPTION/>** : [&lt;ROW/>](./Row)

The &lt;OPTION/> widget is used by the [&lt;CHECKBOX/>](./CheckBox), [&lt;RADIO/>](./Radio), [&lt;SELECT/>](./Select) and [&lt;TYPEAHEAD/>](./Typeahead) widgets to specify selectable options.

Create an &lt;OPTION/> for each distinct **value** you wish to represent. An &lt;OPTION/> can also specify a simple text **label** to display in place of its **value**. If **label** is omitted, **value** is used in its place. Alternatively, the option's **label** can be composed of child widgets by placing them inside of the &lt;OPTION/> tag as show in *example #2* below.

When used as part of a [&lt;TYPEAHEAD/>](./Typeahead), the option can contain one ore more [&lt;TAG/>](./Tag) widget's. 

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| type            | string |         | empty, nomatch, nodata, prototype |
| value           | string |         | The **value** of the option when selected. If ommitted, **label** is used in its place.  |
| label           | string |         | The text value to display. If ommitted, **value** is used in its place. Labels can also be made up of other **widgets** (*example #2).    |
| selected        | boolean|  false  | Selects the option by default. Not this only applies to the [&lt;CHECKBOX/>](./CheckBox)     |

## Examples

###### Example #1 : a checkbox with 4 options

```xml
    <CHECKBOX id="checkboxinput" size="65">
        <OPTION value="a" label="A" selected="true"/>
        <OPTION value="b" label="B"/>
        <OPTION value="c" label="C" selected="true"/>
        <OPTION value="d" label="D"/>
    </CHECKBOX>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/checkbox-example3.xml)


###### Example #2 : a checkbox with decorated options 

```xml
<CHECKBOX id="monthcheckbox" data="MONTHS">
   <OPTION value="{data.month}" >
      <ICON icon="calendar_month"/>        
      <TEXT value="{data.month}"/>            
   </OPTION>  
</CHECKBOX>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/checkbox-example4.xml)

## Other Widgets You May Find Useful:
- [&lt;CHECKBOX/>](./Checkbox)
- [&lt;RADIO/>](./Radio)
- [&lt;SELECT/>](./Select)
- [&lt;TYPEAHEAD/>](./Typeahead)
- [&lt;TAG/>](./Tag)