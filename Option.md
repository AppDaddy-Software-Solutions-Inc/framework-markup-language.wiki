## Overview

The [`OPTION`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget is a direct child of [`SELECT`], [`RADIO`], and [`CHECKBOX`]. It is used to populated the widgets listed above, as well as choose their internal aesthetics. [`OPTION`] can hold any number of internal widgets. 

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
				- [(*fig. b*)](#fig-a)
				- [(*img. b*)](#img-a)
				- [(*fig. c*)](#fig-a)
				- [(*img. c*)](#img-a)
				- [(*fig. d*)](#fig-a)
				- [(*img. d*)](#img-a)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
- To define the internal values and UI for its parent.

#### Ideals:
- Use one or multiple [OPTION] widgets as a hardcoded value populator. 
- As a prototype to populate its parent from a [DATABROKER].

#### Restrictions:
- [`OPTION`] widgets will make their `label` attribute the `value` if no `value` is specified.
- An [`OPTION`] can only be a child of [`CHECKBOX`], [`RADIO`], and [`SELECT`] widgets.
- An [`OPTION`] can be selected by default by setting its parents `value` to that of the [`OPTION`]/s you want selected by default.
- Widgets like [`SELECT`] will add a blank [`OPTION`] by default unless disabled.



<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id  | String   | null   | The Id of the form used for databinding.  | . |
| Visible | bool  | true | If the widget is visible.| |
| Label  | String   | null   | The label on the [`OPTION`]. This becomes the value if no value is specified| . |
| Value | String  | `label` | The value the [`OPTION`] will pass.| |




<br/>
<br/>
<br/>


## Examples
<br/>

```xml

<SELECT id="type" value="" halign="right">
	<OPTION/>
	<OPTION value="debug">
		<LABEL>
			<PADDING all="5">
				<ICON icon="adb" color="green" size="18"/>
			</PADDING>
			<PADDING all="5">
				<TEXT label="Debug"/>
			</PADDING>
		</LABEL>
	</OPTION>\
	<OPTION value="info">
		<LABEL>
			<PADDING all="5">
				<ICON icon="info_outline" color="grey" size="18"/>
			</PADDING>
			<PADDING all="5">
				<TEXT label="Info"/>
			</PADDING>
		</LABEL>
	</OPTION>
	<OPTION value="warning">
		<LABEL>
			<PADDING all="5">
				<ICON icon="report_problem" color="yellow" size="18"/>
			</PADDING>
			<PADDING all="5">
				<TEXT label="Warning"/>
			</PADDING>
		</LABEL>
	</OPTION>
	<OPTION value="error">
		<LABEL>
			<PADDING all="5">
				<ICON icon="report_problem" color="orange" size="18"/>
			</PADDING>
			<PADDING all="5">
				<TEXT label="Error"/>
			</PADDING>
		</LABEL>
	</OPTION>
	<OPTION value="exception">
		<LABEL>
			<PADDING all="5">
				<ICON icon="report" color="red" size="18"/>
			</PADDING>
			<PADDING all="5">
				<TEXT label="Exception"/>
			</PADDING>
		</LABEL>
	</OPTION>
</SELECT>

```
###### (*fig. a*)
A [`SELECT`] with hardcoded [`OPTION`] widgets, a LABEL wrapper, and an [`ICON`] and [`TEXT`] inside.

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/OPTION-figa.png)

###### (*img. a*)
<br/>
<br/>


```xml
<TEMPLATE>
<CHECKBOX id="candelete">
	<OPTION label="Option A"/>
	<OPTION label="Option B"/>
</CHECKBOX>
</TEMPLATE>

```
###### (*fig. b*)
A [`CHECKBOX`] with multiple [`OPTION`] widgets. 

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/OPTION-figb.png)

###### (*img. b*)
<br/>
<br/>

```xml

<TEMPLATE>
    <CARD width="600" height="300" elevation="10" color="blue">
        <RADIO size="50" width="80" value="yes">
            <OPTION value="yes" label="yes"/>
            <OPTION value="no" label="no"/>
        </RADIO>
    </CARD>
</TEMPLATE>
```
###### (*fig. c*)
A [`RADIO`] with multiple [`OPTION`] widgets. 

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/RADIO-figa.png)

###### (*img. c*)
<br/>
<br/>

```xml
<SELECT id="fleet" databroker="fleets">
	<OPTION/>
	<OPTION label="{fleetID'}"></OPTION>
</SELECT>

```
###### (*fig. d*)
A [`SELECT`] with [`OPTION`] widgets populated by a databroker. 

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/OPTION-figd.png)

###### (*img. d*)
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