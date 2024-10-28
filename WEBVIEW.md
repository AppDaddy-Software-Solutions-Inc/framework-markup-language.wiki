## **&lt;WEBVIEW/>** : [ViewableWidget](./ViewableWidget)

The &lt;WEBVIEW/> or &lt;IFRAME/> (legacy) widget is used to display web content.


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| url | string  | null  | The url of the web page |

```xml
<FML  title="WEBVIEW (example1)" linkable="true" center="true" layout="column" keywords="browser iframe web">
	
	<BOX expand="false" bordercolor="red" radius="10" margin="10">
		<WEBVIEW url="https://fml.dev" width="500" height="300"/>
	</BOX>
	
	<BOX expand="false" bordercolor="red" radius="10" margin="10">
		<WEBVIEW url="https://appdaddy.co" width="500" height="300"/>
	</BOX>
	
</FML>
```
## Other Widgets You May Find Useful:

