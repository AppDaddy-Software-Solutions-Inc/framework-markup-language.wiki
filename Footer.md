## **&lt;FOOTER/>** : [**&lt;BOX/>**](./BOX)

The **&lt;FOOTER/>** widget is used inside of the [**&lt;FML/>**](./Fml) template to denote the bottom footer. Footers are statically positioned at the bottom of the page and typically contain multiple child widgets.

If your footer is used on multiple pages, you may want to consider using an [**&lt;INCLUDE/>**](./Include) widget to avoid duplicate code. 

#### Restrictions:
- The **&lt;FOOTER/>** must be a child of the the [**&lt;FML/>**](./Fml) template.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| layout          | string ("row","column","stack")| "stack" | The default child layout  |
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

