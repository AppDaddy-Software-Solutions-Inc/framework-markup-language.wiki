## **&lt;ICON/>** : [ViewableWidget](./ViewableWidget)

The &lt;ICON/> widget creates an icon from the [`flutter icons library`](https://api.flutter.dev/flutter/material/Icons-class.html). 
A complete list of FML icons and their names can be found [here](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/icon-example2.xml).


#### Restrictions:
- The **&lt;ICON/>** can only be monochrome and is limited to the built in library. Consider [&lt;IMAGE/>](./Image) for more detailed graphics.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| icon | string  | null  | The name of the [`ICON`] that will be displayed. |
| size  | int/%  | 32 | The size of the widget/the sized percent of its closest sized parent. |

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

