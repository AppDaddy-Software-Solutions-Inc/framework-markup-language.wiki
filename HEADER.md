## **&lt;HEADER/>** : [**&lt;BOX/>**](./Box)

The &lt;HEADER/> widget is used to display fixed content at the top of the &lt;FML/>(./FML) page. There can be only one &lt;HEADER/> per page. Page &lt;HEADER/>'s are fixed to the top of the page and do not scroll.

If your &lt;HEADER/> is used in several [&lt;FML/>](./FML) pages, consider using the [&lt;INCLUDE/>](./Include) widget to avoid duplicate code. This allows you to write the code once and use it in other templates.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| layout          | string | stack   | Default layout inside the box, Valid entries are **row**, **column**, or **stack** |
| height          | int    | 100     | The height of the header  |

## Examples

###### Example #1 : a simple header with an scrolling body

![img](https://pad.fml.dev/templates/examples/header-example1.png)

```xml
  <HEADER height="133" color="red" layout="row">    
    <BUTTON id="b1" onclick="b1.type.set('outlined'); b2.type.set('text'); b3.type.set('text'); b4.type.set('text')" label="Home"    type="text"  width="150"/>
    <BUTTON id="b2" onclick="b2.type.set('outlined'); b1.type.set('text'); b3.type.set('text'); b4.type.set('text')" label="Camera"  type="text" width="150"/>
    <BUTTON id="b3" onclick="b3.type.set('outlined'); b2.type.set('text'); b1.type.set('text'); b4.type.set('text')" label="Form"      type="text"  width="150"/>
    <BUTTON id="b4" onclick="b4.type.set('outlined'); b2.type.set('text'); b3.type.set('text'); b1.type.set('text')" label="Profile"   type="text"   width="150"/>
  </HEADER>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/header-example1.xml)

###### Example #2 : a header with an scrolling body and the [**&lt;FOOTER/>**](./Footer) from [*Example #1*](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/footer-example1.xml)

![img](https://pad.fml.dev/templates/examples/header-example2.png)

```xml
<FML title="HEADER (example2)" keywords="header">
	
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
	<FOOTER color="{THEME.surface}" height="100">
		<BOX center="true">
			<COLUMN expand="false" halign="center">
				<BUTTON type="outlined" Xenabled="=!noe('{tabview.url}')" onclick="showtemplate()" color="{THEME.inverseprimary}">
					<PAD top="7" bottom="7">
						<ROW expanded="false" valign="center">
							<ICON icon="preview_rounded" color="{THEME.secondary}"/>
							<TEXT label="Show Template" color="{THEME.secondary}" />
						</ROW>
					</PAD>
				</BUTTON>
				<PAD top="10"/>
				<ROW expand="false" valign="center" wrap="true">
					<TEXT width="100%" italic="true" size="10" color="{THEME.onsurface}" label="Flutter Markup Language is a Fair-Source and publicly available community product of"/>
					<PAD right="2"/>
					<IMAGE url="https://fml.dev/assets/images/appdaddy_icon.png" width="20" height="20"/>
					<TEXT italic="true" size="10" color="{THEME.onsurface}" label="AppDaddy Software Solutions Inc. To get started using FML visit"/>
					<PAD right="4"/>
					<LINK onclick="open('https://fml.dev')">
						<TEXT size="10" color="blue" label="***FML.DEV***"/>
					</LINK>
				</ROW>
			</COLUMN>
		</BOX>
	</FOOTER>
</FML>
``` 

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/header-example2.xml)


## Other Widgets You May Find Useful:
- [&lt;FOOTER/>](./Footer)
- [&lt;INCLUDE/>](./Include)
- [&lt;BREADCRUMB/>](./Breadcrumb)
