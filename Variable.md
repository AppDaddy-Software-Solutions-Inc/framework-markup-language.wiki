## Overview

The `VARIABLE`/`VAR` widget is a purely functional widget that holds a bindable value.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*fig. b*)](#fig-b)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
- For repeated values within the template, such as a color applied to all buttons.
- In conjunction with events to create a reactive UI.
- As a switch to check values coming in from a databroker. 

#### Ideals:
- Use as a mutable, bindable piece of data.
- Use to organize important values at the top of the template
- Use to locally scope values within widgets such as [`LIST`](./List) Items or [`TABLE`](./Table) Rows

#### Restrictions:
- It is important to be cautious of the navigation stack as VARs are disposed with their template framework and hold values if the page is still open even if behind the current navigation.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id    | String   | null     | The id of the widget used for databinding. |
| value  | Int  | null     | The value of the variable, can be an eval that returns a value. |
| onchange  | String | null     | A string of events that will execute AFTER the value has changed. |
| global | bool | false | Sets if the var is accessible across all templates. |

## Examples

###### (*fig. a*)
A `VAR` being set by a `FORM`s `oncomplete`, and `ICON` returning a color based on that value. 
```xml
<TMPL8>
	<VAR id="colorpick" value="red"/>
	<FORM oncomplete="set('colorpick', 'green')">
	</FORM>
	<ICON color="{colorpick}" icon="save"/>
</TMPL8>

```

###### (*fig. b*)
A `VAR` setting itself based on an incoming value and passing that value to an icon to be set. 
```xml
<TMPL8>
	<GET id="broker" url="api/get/shipments" />
	<VAR id="iconpick" value="=({broker.transport_vehicle == 'train' ? 'directions_train' : 'bus_alert')"/>
	<ICON color="black" icon="{iconpick}"/>
</TMPL8>
```

### Other Widgets You May Find Useful:
- [Databinding](./Databinding-Basics)
- [`Events`](./Event)
- [`LIST`](./List)
- [`TABLE`](./Table)

