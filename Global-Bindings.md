The [`GLOBAL BINDINGS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) are system wide bindables that are returned in any widgets scope. [`SYSTEM.`] [`USER.`] and [`CLOCK.`] are used to access these bindings. 
<br/>



#### Table Of Contents

- [Overview](#overview)
		- [Table Of Contents](#table-of-contents)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Event Types](#eventtypes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*fig. b*)](#fig-b)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
To access variables defined by the software.

#### Ideals:
- `SYSTEM.binding` returns the system variables.
- `CLOCK.binding` returns a created clock variable, outside of the system time.
- `USER.binding` returns the user record variables, which are mapped from the API's returned document.

#### Restrictions:
- `USER.` are custom mapped vars and can contain whatever the developer has specified. 
- `CLOCK.` only ticks if it is being listened for by a binding or other widget.


<br/>
<br/>


## SYSTEM Types
| Name            | Type   | Description | 
|-----------------|--------|:-------------:|
| platform | string | Will return mobile, web or desktop. | 
| version | int  | Will return the version number. |
| uuid  | string | Will return a unique uuid. |
| connected | bool | Will return true/false if connected to a network. |
| year  | int | Will return the year. |
| month | int  | Will return the month as an integer. |
| day | int | Will return the day. |
| hour | int | Will return the hour. |
| minute | int | Will return the minute. |
| second | int   | Will return the second. |


## CLOCK Types
| Name            | Type   | Description |
|-----------------|--------|:-------------:|
| year  | int | Will return the number of years the clock has been ticking for. |
| month | int  | Will return the number of months the clock has been ticking for. |
| day | int | Will return the number of days the clock has been ticking for. |
| hour | int | Will return the number of hours the clock has been ticking for. |
| minute | int | Will return the number of minutes the clock has been ticking for. |
| second | int   | Will return the number of seconds the clock has been ticking for. |



<br/>
<br/>


## Examples
<br/>

```xml

<VAR id="test" value="{SYSTEM.platform}">


```
###### (*fig. a*)
Will return the platform the software is running on.   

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