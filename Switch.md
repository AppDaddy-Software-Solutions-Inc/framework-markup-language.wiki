## **&lt;SWITCH/>** : [FormField](./FormField)

The **&lt;SWITCH/>** is a really simple animated switch button that holds a true/false value.

#### Restrictions: 
- Do not use a **&lt;SWITCH/>** where by default the value should be null
-  **&lt;SWITCH/>** can only have a true/false state

## Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| value | bool | false | defaults to false if not set in template, true shows an on switch, false shows an off switch | |
| color           |        |          | The [color](Colors) of the switch when **"false"**. Can be specified as a comma separated list (**color**, **color2**, **color3**) | 
| color2          | color  |          | The [color](Colors) of the switch when **"true"**. See **color** above. | 
| color3          | color  |          | The [color](Colors) of the switch track. See **color** above. | 

## Example
```dart
<BOX layout="row" center="true" expand="false">
	<SWITCH id="sw" />
	<TEXT size="28" value="={sw} ? ':hear_no_evil:' : ':see_no_evil:'" />
</BOX> 
```
Bind to the value directly by the id `sw` or do `sw.value` to determine the `SWITCH`'s current bool value.

![Off](https://fml.dev/images/docs/switchoff.png) ![On](https://fml.dev/images/docs/switchon.png)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/switch-example1.xml)

## Other Widgets You May Find Useful:
- [BUTTON](./Button)
