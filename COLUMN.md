## **&lt;COLUMN/>** : [**&lt;BOX/>**](./BOX)

The **&lt;COLUMN/>** or **&lt;COL/>** widget lays out its children vertically. When not given a height and/or width, the column will grow to its parents size in the vertical, and shrink to its largest child in the horizontal. 

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| layout          | string | "column" | Fixed override on **&lt;BOX/>**. Cannot be changed |
| expand          | bool   | true    | If the widget expands to fill its parent, or shrinks to fit its children. By default, the **&lt;COLUMN/>** widget expands vertically to fill the available space and shrinks horizontally to the width of its largest child. If the vertical space is infinite, typically when wrapped in a vertical [**&lt;SCROLLER/>**](./Scroller), the **&lt;COLUMN/>** will automatically shrink vertically to fit its children rather than expand to fill the parent. |

## Examples

###### Example #1 - a basic column with an alignment*
```xml
<FML title="COLUMN (example1)" linkable="true">
    <COL valign="between" bordercolor="red" radius="10" margin="20" padding="20">
       <TEXT value="Hello World!"/>
       <TEXT value="Hello World!"/>
       <TEXT value="Hello World!"/>
       <TEXT value="Hello World!"/>
    </COL>
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/column-example1.xml)

###### Example #2 - column with user selectable layout*
```xml
<FML title="COLUMN (example2)" layout="column">
	<ROW>
		<COL expand="false"  margin="5">
			<TEXT size="12" value="Vertical Alignment"/>
			<SELECT id="verticalalignment" value="center" hint="Vertical Layout" width="200">
				<OPTION value="center" />
				<OPTION value="start" />
				<OPTION value="end" />
				<OPTION value="between" />
				<OPTION value="around" />
			</SELECT>
		</COL>
		<COL expand="false"  margin="5">
			<TEXT size="12" value="Horizontal Alignment"/>
			<SELECT id="horizontalalignment" value="center" hint="Horizontal Layout" width="200">
				<OPTION value="center" />
				<OPTION value="start" />
				<OPTION value="end" />
			</SELECT>
		</COL>
	</ROW>
	<BOX center="true" border="all" borderwidth="2" bordercolor="orange600" height="80%">
		<COL valign="{verticalalignment}" halign="{horizontalalignment}" height="100%" width="100%">
			<BOX radius="56" color="red400" expand="false">
				<TEXT value="F" size="56" />
			</BOX>
			<BOX radius="56" color="indigo200" expand="false">
				<TEXT value="M" size="56"/>
			</BOX>
			<BOX radius="56" color="blue200" expand="false">
				<TEXT value="L" size="56"/>
			</BOX>
			<BOX radius="56" color="green200" expand="false">
				<TEXT value=":smile:" size="56"/>
			</BOX>
		</COL>
	</BOX>
</FML>	
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/column-example2.xml)

For in-depth examples and full applications, [visit fml.dev](https://fml.dev/)!

## Other Widgets You May Find Useful:
- [Layout Basics](./Layout-Basics)
- [&lt;BOX/>](./Box)
- [&lt;ROW/>](./Row)
- [&lt;STACK/>](./Stack)
