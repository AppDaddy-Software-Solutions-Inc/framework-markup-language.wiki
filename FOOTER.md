## **&lt;FOOTER/>** : [**&lt;BOX/>**](./Box)

The &lt;FOOTER/> widget is used to display fixed content at the bottom of an &lt;FML/>(./FML) page. There can be only one &lt;FOOTER/> per page. Page &lt;FOOTER/>'s are fixed to the bottom of the page and do not scroll.

If your &lt;FOOTER/> is used in several [&lt;FML/>](./FML) pages, consider using the [&lt;INCLUDE/>](./Include) widget to avoid duplicate code. This allows you to write the code once and use it in other templates.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| layout          | string | stack   | Default layout inside the box, Valid entries are **row**, **column**, or **stack**  |
| height          | int    | 50      | The height of the footer |

## Examples

###### *Example #1 : a simple footer laid out as a row*
```xml
<FML>
    <FOOTER height="33" color="#272727" layout="row" valign="center" halign="between">
            <BUTTON onclick="" value="Home" color="white" type="outlined"/>
            <BUTTON onclick="" value="Camera" color="white"/>
            <BUTTON onclick="" value="Form" color="white"/>
            <BUTTON onclick="" value="Profile" color="white"/>
    </FOOTER>

    <SCROLLER>
        <BOX center="true" color="#E4E4E4" height="60%">
            <TEXT style="h6"> Section 1 </TEXT>
        </BOX>
        <BOX center="true" color="#EFEFEF" height="60%">
            <TEXT style="h6"> Section 2 </TEXT>
        </BOX>
    </SCROLLER>
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/footer-example1.xml)

## Other Widgets You May Find Useful:
- [&lt;BREADCRUMB/>](./Breadcrumb)
- [&lt;HEADER/>](./Header)

