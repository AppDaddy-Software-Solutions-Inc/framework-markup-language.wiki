## Overview

The [`SELECT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget creates a dropdown that can contain hardcoded values of [`OPTION`] or populate from a [`DATABROKER`].

<br/>



#### Table Of Contents

- [Overview](#overview)
		- [Table Of Contents](#table-of-contents)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
-To create a selectable dropdown list for a user to choose values. This list can be searchable as well as take new values if `inputenabled` and `typeahead` attributes are true.

#### Ideals:
-When items are needed that retain a specific value.

-When items are needed to be viewed that can only be specific values.

#### Restrictions:


<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id    | String   | null     | The id of the widget used for databinding. |
| Mandatory   | bool  | false     | If the FORM will alarm you if this value is empty upon submission. |
| Visible   | bool  | true     | The visibility of the widget, if this is false the form will not submit the value unless `post` is set to true. |
| editable    | bool   | true     | if you can change the vaue of the select. |
| enabled   | bool   | true     | If the user can interact with the select. |
| Inputenabled    | bool   | false     | Only works if `Typeahead` is set to true. The select will act like an input and accept non option values. |
| Value   | String   | null     | The value of the Select on startup. |
| defaultvalue   | String   | null     | The value of the SELECT if no value is entered upon posting. |
| Width    | Int   | null     | The width of the select. The default is the size of the largest `OPTION` |
| Onchange   | String   | null     | The EVENT string to be executed when the SELECT is changed. |
| Post   | bool   | null     | If the document will post. True will post even when visibility is false, false will never post, null will post when visible. |
| Typeahead  | bool   | null     | If the widget is searchable. |
| Databroker | String   | null     | The databroker that populates the options. |
| Addempty  | bool   | true     | If the SELECT will add an empty value at the start of the list when pulling values from a `DATABROKER`. |



<br/>
<br/>


## Examples
<br/>

```xml
<TEMPLATE>

		<DATABROKER id="site" autoexecute="true">
			<URL>
				<![CDATA[/api/query/sites]]>
			</URL>
		</DATABROKER>

<PADDING all="20">
<SELECT databroker="site" typeahead="true" post="true" width="300">
	<OPTION value="{k}" label="{v}"/>
</SELECT>
</PADDING>

</TEMPLATE>


```
###### (*fig. a*)
A SELECT returning databroker values that is searchable.

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/tree/main/doc/img/SELECT-figa.png)
###### (*img. a*)


<br/>
<br/>

```xml

<PADDING all="20">
<SELECT post="true">
	<OPTION value="1" label="YES"/>
	<OPTION value="2" label="NO"/>
	<OPTION value="3" label="MAYBE"/>
</SELECT>
</PADDING>
```
###### (*fig. b)
A `SELECT` with hardcoded `OPTION`s that is not searchable and its width to default.

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/tree/main/doc/img/SELECT-figb.png)
###### (*img. b*)


<br/>
<br/>
<br/>



### Other Widgets You May Find Useful:
- [Locations Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget)
- [Databroker Widget]()
- [Framework Widgets](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Framework-Wrapped-Widgets)
<br/>
<br/>
<br/>