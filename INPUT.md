## **&lt;INPUT/>** : [FormField](./FormField)

The &lt;INPUT/> widget creates an editable text field to take in, edit, update, validate and mask user data. The &lt;INPUT/> widget is a [form field](./FormField) widget, but can be used outside of a [&lt;FORM/>](./Form) as well.

#### Restrictions:

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| <h3>Behavior</h3> 
| type  | string |  | Shorthand for a mix of **mask** and validation: <br><list><li>**email** : valid email address</li><li>**phone** : valid phone number in format +# (###) ### ####</li><li>**currency** : curreny formatted as $$$.$$</li><li>**credit** : credit card number</li><li>**cvc** : credit card 3 digit pin in format ###</li><li>**bool** : restricted to 0 and 1</li><li>**numeric** : valid number ###.##</li><li>**int** : **numeric** : valid integer ###</li><li>**expiry**  : Valid expiry date in format MM/YY</li></list> | | 
| allow | string |  | A regex expression which defines allowable input characters | |
| deny  | string |  | A regex expression which defines restricted input characters | |
| mask  | string |  | The masking used for formatting typed characters. Uses [Flutter Multi Formatter](https://pub.dev/packages/flutter_multi_formatter) for masking. | |
| keyboardinput | string | next | *mobile* keyboard input action: <list><li>**next**</li><li>**done**</li><li>**go**</li><li>**search**</li><li>**send**</li></list> | |
| keyboardtype | string | text | *mobile* keyboard display type: <list><li>**text**</li> <li>**url**</li><li>**name**</li><li>**number**</li><li>**numeric**</li><li>**datetime**</li><li>**emailaddress**</li><li>**phone**</li><li>**streetaddress**</li><li>**multiline**</li></list> | |
| clear | bool | false | Display the default field **clear** button (top right) of the input. | |
| debounce | int | 1000 | Duration in milliseconds where a pause in typing longer that this value, automatically commits the string. When set to 0, the typed value is committed only after the field loses focus  | |
|  <h3>Size</h3> 
| length | int |  | The max length in characters allowed. | |
| width | int | 200 | width of the input field. Expands to fill its parent unless the parent had an infinite width in which case the input is limited to 200 pixels. | |
| size | int | 16 | Input font size | |
| lines | int | 1 | The minimum number of lines to display | |
| maxlines | int | | The maximum number of lines to display  | |
| dense | bool | false | Set true for a more compact version of the input for small areas | |
| <h3>Borders</h3> 
| border | string | all | <list><li>**all**</li><li>**none**</li><li>**underline**</li><li>**bottom**</li></list> | |
| bordercolor | string | | The [color](Colors) of the border | |
| borderwidth | 1 | Theme | The width in pixels of the border | |
| radius | int | 2 | The corner radius of the border. Applies only for **border="all"**| |
| <h3>Display</h3> 
| hint | string |  | The hint text to display when empty | |
| obscure | bool | false | Obscure the input visual (ex: passwords) | |
| icon | string | n/a | The prefix [icon](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/icon-example2.xml) to display | |
| halign | string | start | The text alignment within the input. <list><li>**start**</li><li>**end**</li><li>**center**</li></list> | |
| padding | int | 2 | The padding around the characters in the field. | |
| textcolor | List, colors | Theme | Input font color  ="enabled, disabled, hint, error" | |
| case | string | mixed | The case of the typed text. <list><li>**upper**</li><li>**lower**</li><li>**mixed**</li></list>| |

## Properties
| Name            | Values | Default | Description |
|-----------------|--------|---------|-------------|
|                 |        |         |             |

## Events
| Name            | Description |
|-----------------|-------------|
| onchange | The string of events executed on value change. | |
| onfocus  | The string of events executed when the input receives focus. | |
| onblur   | The string of events executed when the input loses focus. | |

## Methods
| Name            | Description |
|-----------------|-------------|
|                 |             |

## Examples

###### Example #1 - 3 inputs using the various attributes and showing the error state. 

![img](https://fml.dev/templates/examples/input-example1.png)

```xml
<FML center="true" layout="column">

  <INPUT id="mobile" mask="### ### ####" allow="0-9" keyboardtype="number" width="70%" maxwidth="300" radius="2" value="" hint="Mobile Number, 10 digits, no country code" margin="10"/>
  <INPUT id="mobiletype" type="phone" width="70%" maxwidth="300" radius="99" hint="Mobile Number autodetect country" margin="10" />
  <INPUT id="Password"   type="password" width="70%" maxwidth="300" radius="99" hint="Password" margin="10"/>

</FML>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/input-example1.xml)

### Other Pages You May Find Useful:
- [&lt;ALARM/>](./Alarm)
- [&lt;FORM/>](./Form)
- [&lt;SELECT/>](./Select)
- [&lt;TYPEAHEAD/>](./Typeahead)