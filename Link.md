## Overview

The [`LINK`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Link) widget creates a clickable wrapper around a widget. 

<br/>



#### Table Of Contents

- [Overview](#overview)
		- [Table Of Contents](#table-of-contents)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
	- [Other Widget(s) You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
- To make a widget interactable without the overhead that comes with using a `<BUTTON>`
- Application linking to a outside software for phoning / text(sms) messaging / emailing / facetime 
- To perform an event on less common user haptic feedback such as `doubletap`/`longpress`

#### Ideals:
- Before using a link ensure a `<BUTTON>` would not suffice for your use-case.

#### Restrictions:
- You may only choose one of the following attributes within a `<LINK>` widget: `url` / `onclick` / `ondoubletap` / `onlongpress` 


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id    | String   | null     | The id of the widget used for databinding. |
| enabled | bool  | 'true'  | Whether or not you can click the link. |
| hint | String  | null  | hint text indicating what the link will do |
| url | String  | null  | The url the link activates on click/tap |
| onclick | String  | null  | The event the link activates on click/tap |
| onlongpress | String  | null  | The event the link activates on a long press |
| ondoubletap | String  | null  | The event the link activates on a double click/tap |


## Examples

```xml
<ROW>
	<LINK url="mailto:info@appdaddy.co">
		<COL halign="center" valign="center">
			<ICON icon="email_outlined" size="30" color="grey"/>
			<BOX height="20" width="0"/>
			<TXT value="info@appdaddy.co" color="grey" width=""/>
		</COL>
	</LINK>
	<LINK url="tel:16133406481">
		<COL halign="center" valign="center">
			<ICON icon="local_phone_outlined" size="30" color="grey"/>
			<BOX height="20" width="0"/>
			<TXT value="+1.613.340.6481" color="grey" width=""/>
		</COL>
	</LINK>
	<LINK onclick="open('https://discord.gg/NEXAXmNXTZ')">
		<COL halign="center" valign="center">
			<IMAGE url="assets/images/Discord-Logo-White.svg" height="30" />
			<BOX height="20" width="0"/>
			<TXT value="appdaddy#3003" color="grey" width=""/>
		</COL>
	</LINK>
</ROW>

```

### Other Widget(s) You May Find Useful:
- [Button Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Button)