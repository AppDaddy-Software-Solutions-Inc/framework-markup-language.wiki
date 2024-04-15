## FOOTER : [BOX](./Box)

The **&lt;FOOTER/>** widget is used inside of the [**&lt;FML/>**](./Fml) template to denote the bottom footer. Footers are statically positioned at the bottom of the page and typically contain multiple child widgets.

If your footer is used on multiple pages, you may want to consider using an [**&lt;INCLUDE/>**](./Include) widget to avoid duplicate code. 

#### Restrictions:
- The **&lt;FOOTER/>** must be a child of the the [**&lt;FML/>**](./Fml) template.

## Attributes :: [VisibleWidget](./VisibleWidget) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| color | color   | null     | The color of the widgets background. |
| height | int   | int  | The height of the widget . |

## Examples

```xml
<FML>
    <FOOTER height="33" color="#272727">
        <ROW center="true">
            <BUTTON onclick="" value="Home" color="white" type="outlined"/>
            <BUTTON onclick="" value="Camera" color="white"/>
            <BUTTON onclick="" value="Form" color="white"/>
            <BUTTON onclick="" value="Profile" color="white"/>
        </ROW>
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

![Example](https://fml.dev/images/docs/footer.png)

## Other Widgets You May Find Useful:
- [BREADCRUMB](./Breadcrumb)
- [HEADER](./Header)
- [IMAGE](./Image)
- [IMAGE](./Image)
- [STACK](./Stack)
- [TEXT](./Text)

