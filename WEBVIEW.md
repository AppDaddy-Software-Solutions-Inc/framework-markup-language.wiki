## **&lt;WEBVIEW/>** : [ViewableWidget](./ViewableWidget)

The &lt;WEBVIEW/> or &lt;IFRAME/> (legacy) widget is used to display web content.


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| url | string  | null  | The url of the web page |

## Examples

###### Example #1 : a simple webview showing 2 inline frames

![img](https://pad.fml.dev/templates/examples/webview-example1.png?v=1)

```xml
<FML center="true" layout="column">
	
	<BOX expand="false" bordercolor="red" radius="10" margin="10">
		<WEBVIEW url="https://fml.dev" width="500" height="300"/>
	</BOX>
	
	<BOX expand="false" bordercolor="red" radius="10" margin="10">
		<WEBVIEW url="https://appdaddy.co" width="500" height="300"/>
	</BOX>
	
</FML>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/webview-example1.xml)

## Other Widgets You May Find Useful:

