## **&lt;ICON/>** : [ViewableWidget](./ViewableWidget)

The &lt;ICON/> widget creates an icon from Flutter's icon [library](https://api.flutter.dev/flutter/material/Icons-class.html). 

A complete list of possible icons and their respective **id**'s (names) can be viewed [here](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/icon-example2.xml).

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| value | icon          | string  |        | The name of the icon as shown [here](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/icon-example2.xml).| ✔|
| size            | int/%   | 32     | The size of the icon |

## Examples

###### *Example #1 : An icon inside of a [&lt;BUTTON/>](./Button). 
```xml
<FML title="ICON (example1)" linkable="true" center="true">
  <BUTTON onclick="toast('Saved')">
    <ICON icon="save" color="blue" size="64"/>
  </BUTTON>
</FML>
```  
![Icon Example](https://fml.dev/images/docs/ICON-figa.png)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/icon-example1.xml)

## Other Widgets You May Find Useful:
- [`BUTTON`](./Button)
- [`TOOLTIP`](./Tooltip)

