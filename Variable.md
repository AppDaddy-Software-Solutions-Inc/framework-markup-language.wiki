## Overview

The [`VAR`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget is a simple variable declaration for use during databinding. All values are interpreted as strings and parsed as lowercase when checking for an evaluation.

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
-To create a mutable piece of data for custom event functions.

#### Ideals:
-For handling values across a template that are related or the same.
-In conjunction with events to create a reactive UI.
-As a switch to check values coming in from a databroker. 

#### Restrictions:
-VARS id is always parsed as a lowercase string.
-Values are always parsed as a lowercase string when being evaluated.
-The value must never return null.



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
- [Locations Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget)
- [Databroker Widget]()
- [Framework Widgets](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Framework-Wrapped-Widgets)
<br/>
<br/>
<br/>