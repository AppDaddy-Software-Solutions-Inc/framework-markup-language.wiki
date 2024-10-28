## **&lt;FOOTER/>** : [**&lt;BOX/>**](./Box)

The &lt;FOOTER/> widget is used to display fixed content at the bottom of an [&lt;FML/>](./FML) page. There can be only one &lt;FOOTER/> per page. Page &lt;FOOTER/>'s are fixed to the bottom of the page and do not scroll.

If your &lt;FOOTER/> is used in several [&lt;FML/>](./FML) pages, consider using the [&lt;INCLUDE/>](./Include) widget to avoid duplicate code. This allows you to write the code once and use it in other templates.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| layout          | string | stack   | Default layout inside the box, Valid entries are **"row"**, **"column"**, or **"stack"**  |
| height          | int    | 50      | The height of the footer |

## Examples

###### Example #1 : a simple footer

![img](https://pad.fml.dev/templates/examples/footer-example1.png)

```xml
  <FOOTER height="100" layout="row" color="#0000FF66" valign="center">

        <BUTTON type="outlined"  onclick="showtemplate()" margin="10">
              <ICON icon="preview_rounded"/>
              <TEXT label="Show Template"/>
        </BUTTON>

          <TEXT  italic="true" size="10" color="{THEME.onsurface}" label="Flutter Markup Language is a Fair-Source and publicly available community product of"/>

          <ICON icon="appdaddy"/>

          <TEXT italic="true" size="10" color="{THEME.onsurface}" label="AppDaddy Software Solutions Inc. To get started using FML visit"/>

          <PAD right="4"/>

          <LINK onclick="open('https://fml.dev')">
            <TEXT size="10" color="blue" label="***FML.DEV***"/>
          </LINK>
          
  </FOOTER>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/footer-example1.xml)

## Other Widgets You May Find Useful:
- [&lt;BREADCRUMB/>](./Breadcrumb)
- [&lt;HEADER/>](./Header)

