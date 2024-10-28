## **&lt;LINK/>** : [**ViewableWidget**](./ViewableWidget)

The &lt;LINK/> widget creates a clickable wrapper around one or more child widgets. 

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| layout          | string | column| Fixed. Cannot be changed.
| enabled         | bool   | true  | Whether or not you can click the link. |
| url             | string |       | If provided, the url is opened (launched) when the linked is **clicked**. |

## [Events](./Events)

| Name            | Description |
|-----------------|-------------|
| onclick         | A list of `;` separated [event](./Events)'s to [evaluate](./Eval) and execute on **click**. Fires after the **url** (if provided) is lauched  |
| onlongpress     | A list of `;` separated [event](./Events)'s to [evaluate](./Eval) and execute on a **long press** |
| ondoubletap     | A list of `;` separated [event](./Events)'s to [evaluate](./Eval) and execute on **double click** |

## Examples

###### Example #1 : A simple example showing 3 links.

![img](https://pad.fml.dev/templates/examples/link-example1.png)

```xml
<FML title="LINK (example1)" linkable="true" layout="row" halign="around">
	<LINK url="mailto:info@fml.dev" onclick="alert('Clicked')" ondoubletap="alert('Double Clicked')" onlongpress="alert('Long Press')">>
		<COL halign="center" valign="center">
			<ICON icon="email_outlined" size="30"/>
			<BOX height="20" width="0"/>
			<TXT value="info@fml.dev" />
		</COL>
	</LINK>
	<LINK url="tel:16133406481">
		<COL halign="center" valign="center">
			<ICON icon="local_phone_outlined" size="30"/>
			<BOX height="20" width="0"/>
			<TXT value="+1.613.340.6481" />
		</COL>
	</LINK>
	<LINK onclick="open('https://discord.gg/NEXAXmNXTZ')">
		<COL halign="center" valign="center">
			<ICON icon="discord"  height="30" />
			<BOX height="20" width="0"/>
			<TXT value="FML Discord"/>
		</COL>
	</LINK>
</FML>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/link-example1.xml)

### Other Widget(s) You May Find Useful:
- [&lt;GESTURE/>](./Gesture)
- [&lt;BUTTON/>](./Button)