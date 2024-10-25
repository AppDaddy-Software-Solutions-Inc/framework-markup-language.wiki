## **&lt;HEADER/>** : [**&lt;BOX/>**](./Box)

The &lt;HEADER/> widget is used to display fixed content at the top of the &lt;FML/>(./FML) page. There can be only one &lt;HEADER/> per page. Page &lt;HEADER/>'s are fixed to the top of the page and do not scroll.

If your &lt;HEADER/> is static, but is used on many &lt;FML/>(./FML) pages, consider using the [&lt;INCLUDE/>](./Include) widget to avoid duplicate code. This allows you to write the code once and use it in other templates.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| layout          | string | stack   | The color of the header background. |
| color           | color  |         | The color of the header background. |
| height          | int    | 100     | The height of the header  |

## Examples

###### Example #1 : a simple header with an scrolling body

![img](https://pad.fml.dev/templates/examples/header-example1.png)

```
<HEADER height="133" color="red" layout="row">    
  <BUTTON onclick="" value="Home"  type="outlined"/>
  <BUTTON onclick="" value="Camera" color="white"/>
  <BUTTON onclick="" value="Form" color="white"/>
  <BUTTON onclick="" value="Profile" color="white"/>
</HEADER>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/header-example1.xml)

###### Example #2 : a header with an scrolling body and the [**&lt;FOOTER/>**](./Footer) from [*Example #1*](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/footer-example1.xml)

![Example](https://fml.dev/images/docs/header.gif)

```xml
<!-- The Page Header -->
<HEADER height="150" color="#272727">
	<BOX center="true">
		<TEXT style="h4" color="white">Header Title</TEXT>
	</BOX>
	<POSITIONED bottom="0" left="2">
		<BUTTON onclick="back()" size="20">
			<ICON icon="arrow_back" color="white" size="20"/>
		</BUTTON>
	</POSITIONED>
	<POSITIONED bottom="5" left="40">
		<BREADCRUMB height="20" color="white" />
	</POSITIONED>
</HEADER>

<!-- The Page Body -->
<SCROLLER>
	<BOX center="true" color="#E4E4E4" height="500">
		<TEXT style="h6" color="black"> Section 1 </TEXT>
	</BOX>
	<BOX center="true" color="#EFEFEF" height="500">
		<TEXT style="h6" color="black"> Section 2 </TEXT>
	</BOX>
</SCROLLER>

<!-- The Page Footer -->
<INCLUDE url="https://pad.fml.dev/templates/examples/footer-example2.xml"/>
``` 

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/header-example2.xml)


## Other Widgets You May Find Useful:
- [&lt;BREADCRUMB/>](./Breadcrumb)
- [&lt;FOOTER/>](./Footer)
