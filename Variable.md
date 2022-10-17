## Overview

The `VARIABLE`/`VAR` widget is a purely functional widget that holds a bindable value.

<br/>



#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
		- [Table of Contents](#table-of-contents)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*fig. a*)](#fig-a-1)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
- For repeated values within the template, such as a color applied to all buttons.
- In conjunction with events to create a reactive UI.
- As a switch to check values coming in from a databroker. 

#### Ideals:
- Use as a mutable, bindable piece of data.
- Use to organize important values at the top of the template
- Use to locally scope values within widgets such as [`LIST`](./List) Items or [`TABLE`](./Table) Rows

#### Restrictions:
- `VAR`



<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id    | String   | null     | The id of the widget used for databinding. |
| Value  | Int  | null     | The value of the variable, can be an eval that returns a value. |
| Onchange  | String | null     | A string of events that will execute AFTER the value has changed. |
| global | bool | false | Sets if the var is accessible across all templates. |




<br/>
<br/>


## Examples
<br/>

```xml
<TEMPLATE>
 <VAR id="colorpick" value="red"/>
   <ICON color="{colorpick}" icon="save"/>
 <FORM oncomplete="set('colorpick', 'green')">
 </FORM>
</TEMPLATE>


```
###### (*fig. a*)
A [VAR] being set by a [`FORM`]s `oncomplete`, and [`ICON`] returning a color based on that value. 
<br/>
<br/>



```xml
<TEMPLATE>
<DATABROKER id="broker" url="api/get/shipments">
<VAR id="iconpick" value="eval('{broker.transport_vehicle}'=='train'?'directions_train':'bus_alert')"/>
<ICON color="black" icon="{iconpick}"/>
</TEMPLATE>


```
###### (*fig. a*)
A [VAR] setting itself based on an incoming value and passing that value to an icon to be set. 


<br/>
<br/>
<br/>



### Other Widgets You May Find Useful:
- [Databinding](./Databinding-Basics)
- [`LIST`](./List)
- [`TABLE`](./Table)
<br/>
<br/>
<br/>