## **&lt;LINK/>** : [**ViewableWidget**](./ViewableWidget)

The &kt;LINK/> widget creates a clickable wrapper around a widget. 

#### Restrictions:
- You may only choose one of the following attributes within a `<LINK>` widget: `url` / `onclick` / `ondoubletap` / `onlongpress` 

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| layout          | string  | column| Fixed. Cannot be changed.
| enabled         | bool    | true  | Whether or not you can click the link. |
| onclick         | string  |   | A list of `;` separated [event](./Events)'s to [evaluate](./Eval) and execute on click |
| onlongpress     | string  |   | A list of `;` separated [event](./Events)'s to [evaluate](./Eval) and execute on a long press |
| ondoubletap     | string  |   | A list of `;` separated [event](./Events)'s to [evaluate](./Eval) and execute on double click |

## [Events](./Events)

| Name            | Description |
|-----------------|-------------|
| onclick         | The event the link activates on click/tap |
| onlongpress     | The event the link activates on a long press |
| ondoubletap     | The event the link activates on a double click/tap |

## Examples

```xml
<FML>
    <ROW halign="around">
        <LINK url="mailto:info@appdaddy.co">
            <COL halign="center" valign="center">
                <ICON icon="email_outlined" size="30" color="black"/>
                <BOX height="20" width="0"/>
                <TXT value="info@appdaddy.co" color="black" width=""/>
            </COL>
        </LINK>
        <LINK url="tel:16133406481">
            <COL halign="center" valign="center">
                <ICON icon="local_phone_outlined" size="30" color="black"/>
                <BOX height="20" width="0"/>
                <TXT value="+1.613.340.6481" color="black" width=""/>
            </COL>
        </LINK>
        <LINK onclick="open('https://discord.gg/NEXAXmNXTZ')">
            <COL halign="center" valign="center">
                <IMAGE url="https://cdn-icons-png.flaticon.com/512/5968/5968898.png" height="30" />
                <BOX height="20" width="0"/>
                <TXT value="FML Discord" color="black" width=""/>
            </COL>
        </LINK>
    </ROW>
</FML>
```
![Links](https://fml.dev/images/docs/link.png)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/link-example1.xml)

### Other Widget(s) You May Find Useful:
- [BUTTON](./Button)