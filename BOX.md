## **&lt;BOX/>** : [**ViewableWidget**](./ViewableWidget)

In addition to being the base class for several other widgets, like &lt;ROW/> and &lt;COLUMN/>, the &lt;BOX/> widget can be used independentaly to lay out it children. 

By default, &lt;BOX/> lays out its children vertically, aligned top-left, and expands in both the vertical and horizontal axis to fill its parent. 

By default, the &lt;BOX/> widget expands in both the vertical and horizontal directions to fill its parent container. If **expand** is set to **"false"** the widget will shrink to fit it largest child.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| layout          | string | column  | Default layout of box children. <li>**row**</li><li>**column**</li><li>**col**</li><li>**stack**</li><li>**vertical**</li><li>**horizontal**</li>|
| expand          | bool   | true | If the widget expands to fill its parent, or shrinks to fit its children. By default, &lt;BOX/> expands both horizontally and vertically to fill the available space. <br><br>If either of the available vertical or horizontal space is infinite, typically when wrapped in a [&lt;SCROLLER/>](./Scroller), the &lt;BOX/> will *shrink* rather than expand in that axis. |
| wrap            | bool   | false   | If wrap="true", children are allowed to wrap (take additional lines) when the primary axis is smaller than that required |
| <h3>Color</h3>
| color           | [color](Colors)| transparent         | The primary [color](Colors) of the box background. Can be specified as a comma separated list (**color**, **color2**, **color3** and **color4**) for gradients. | 
| color2          | [color](Colors)|          | The 2nd [color](Colors) of the gradient | 
| color3          | [color](Colors)|          | The 3rd [color](Colors) of the gradient | 
| color4          | [color](Colors)|          | The 4th [color](Colors) of the gradient | 
| gradientstart   | string |   top    | Start position of the gradient. <li>top</li><li>topleft</li><li>topright</li><li>bottom</li><li>bottomleft</li><li>bottomright</li><li>left</li><li>right</li> |
| gradientend     | string |   bottom | End position of the gradient. <li>top</li><li>topleft</li><li>topright</li><li>bottom</li><li>bottomleft</li><li>bottomright</li><li>left</li><li>right</li> |
| <h3>Borders</h3>
| border          | string | none    | Specifies borders on the box. Values include "none", "all", "top", "bottom", "left", "right" "vertical", and "horizontal". If any of the border attributes are specified and border is undefined, it is automaticcaly defaulted to `all`  |
| bordercolor     | string |         | The [**color**](Colors) of the box border, takes hex, RGB, and color names. Can be a single value or a comma seperated list |
| borderwidth     | double | 1       | The width of the widgets borders |
| borderradius    | double |         | The radius of the border corners, set to greater of width/height to create a full circle. Can be a single value or a comma seperated list of up to 4 values (Top Right, Bottom Right, Bottom Left, Top Left) |
| borderlabel      | string |         | Simple inline border label|
| borderlabelcolor | [**color**](Colors) |         | The **borderlabel** [**color**](Colors) |
| borderlabelfont  |        |         | The **borderlabel** font. See available [fonts](https://fonts.google.com/). Font names are case sensitive. |
| borderlabelsize  | double |         | The **borderlabel** font size. |
| <h3>Appearance</h3>
| elevation       | string |         | Default layout inside the box. Valid options include row, column and stack |
| shadowcolor     | string |         | The [**color**](Colors) of the widgets shadow, takes hex, RGB, and color name |
| shadowx         | string |         | The shadow x offset |
| shadowy         | string |         | The shadow y offset |
| blur            | double |         | Blurs the contents of the box. Typical blur value is 5.0 but can be smaller or larger. |
| <h3>Dynamic</h3>
| datasource    | string | | The **id** of a valid [data source](./Datasource). Used for **dynamic** &lt;BOX/> creation. <br><br>For each row in the [data source](./Datasource), a &lt;BOX/> is created using this box as a *prototype*. Each &lt;BOX/> created has a unique [scope](./Databinding-Basics).| |

## Examples

###### Example #1 : a simple box
```xml
<FML center="true">
  <BOX color="red" margin="50" bordercolor="yellow" radius="10"/>
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/box-example1.xml&amp;title=Box&nbsp;Example1)

###### Example #2 : a simple box with elevation and percent sizing
```xml
<FML align="center">
  <BOX color="lightblueaccent" width="50%" height="50%" center="true" radius="10" elevated="1">
    <TEXT bold="true" style="h3" color="blue" value="&lt;BOX /&gt;"/>
  </BOX>
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/box-example1.xml&amp;title=Box&nbsp;Example2)


###### Example #3 : a dynamically sized box with wrapping children
```xml
<FML>
    <!-- Try resizing the display by dragging the splitter handle left/right or by resizing your browser -->
	<ROW layout="row" wrap="true"  width="100%" maxwidth="900" color="transparent">
		<BOX width="145" height="48" bordercolor="amber" center="true" layout="row" padding="10" margin="2">
			<TEXT>Hey Hi Hello 1</TEXT>
			<ICON value="waving_hand" color="orange"/>
		</BOX>
		<BOX width="145" height="48" bordercolor="amber" center="true" layout="row" padding="10" margin="2">
			<TEXT>Hey Hi Hello 2</TEXT>
			<ICON value="waving_hand" color="orange"/>
		</BOX>
		<BOX width="145" height="48" bordercolor="amber" center="true" layout="row" padding="10" margin="2">
			<TEXT>Hey Hi Hello 3</TEXT>
			<ICON value="waving_hand" color="orange"/>
		</BOX>
		<BOX width="145" height="48" bordercolor="amber" center="true" layout="row" padding="10" margin="2">
			<TEXT>Hey Hi Hello 4</TEXT>
			<ICON value="waving_hand" color="orange"/>
		</BOX>
		<BOX width="145" height="48" bordercolor="amber" center="true" layout="row" padding="10" margin="2">
			<TEXT>Hey Hi Hello 5</TEXT>
			<ICON value="waving_hand" color="orange"/>
		</BOX>
		<BOX width="145" height="48" bordercolor="amber" center="true" layout="row" padding="10" margin="2">
			<TEXT>Hey Hi Hello 6</TEXT>
			<ICON value="waving_hand" color="orange"/>
		</BOX>
		<BOX width="145" height="48" bordercolor="amber" center="true" layout="row" padding="10" margin="2">
			<TEXT>Hey Hi Hello 7</TEXT>
			<ICON value="waving_hand" color="orange"/>
		</BOX>
		<BOX width="145" height="48" bordercolor="amber" center="true" layout="row" padding="10" margin="2">
			<TEXT>Hey Hi Hello 8</TEXT>
			<ICON value="waving_hand" color="orange"/>
		</BOX>
	</ROW>
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/box-example3.xml)

###### Example #4 : box with prototype

BOX content can be dynamically created using a prototype. BOX's (rows, columns, stacks) can define a single child (in this example `<COLUMN/>` has a single `<BOX/>` child) and a `data` tag pointing to the datasource (data="db1"). For each row in the datasource `db1`, a corresponding `<BOX/>` and all of its child widgets will be created. Data can be bound using the `{data.<fieldname>}` syntax.

```xml
<FML title="BOX (example4)" linkable="true" layout="stack" center="true">

  <TESTDATA id="db1" rows="25" delay="1"/>

  <!-- Column with Prototype  Widget - Driven by Data -->
  <SCROLLER expand="false">
    <COLUMN data="db1" expand="false" width="145">
      <BOX width="145" height="100" bordercolor="amber" layout="column" padding="10" margin="10" borderlabel="{data.first} {data.last}">
        <TEXT>First: {data.first}</TEXT>
        <TEXT>Last: {data.last}</TEXT>
        <ICON value="waving_hand" color="orange"/>
      </BOX>
    </COLUMN>
  </SCROLLER>

  <BUSY visible="{db1.busy}"/>
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/box-example4.xml)

###### *Example #5 : box with blur*
```xml
<FML title="BOX (example1)" linkable="true" center="true" keywords="blur box border">
  <BOX color="#FFCC3E" margin="50" bordercolor="#FC2D25" radius="0" borderwidth="25" center="true" blur="10">
      <IMAGE url="https://pad.fml.dev/images/pdf.svg" width="200"/>  
  </BOX>  
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/box-example5.xml)

## Other Widgets You May Find Useful:
- [Layout Basics](./Layout-Basics)
- [DataSource](./DataSource)
- [&lt;ROW/>](./Row)
- [&lt;COLUMN/>](./Column)
- [&lt;STACK/>](./Stack)
