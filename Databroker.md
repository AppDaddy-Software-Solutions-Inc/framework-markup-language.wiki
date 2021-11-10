## Overview

The [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget wraps a URL that sends an api call and recieves a response body for databinding. [`DATABROKER`] widgets can have multiple [`FILTER`] widgets to selectively return data from a query.

<br/>



#### Table Of Contents

- [Overview](#overview)
		- [Table Of Contents](#table-of-contents)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Databroker Attributes](#databroker-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
				- [(*fig. b*)](#fig-b)
				- [(*img. b*)](#img-b)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
The [`DATABROKER`] widget is used to return a data package to be used and bound to within the [`FRAMEWORK`]. Curly braces {} are used to denote bindable fields that return a value.  
#### Ideals:
- To return bindable data to inform the user.
- To populate populable widgets like [LIST] or [SELECT].

#### Restrictions:
- ['DATABROKER'] must return valid xml datapackage.

<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | String   | null   | The id of the widget used for databinding. | ✔ |
| url           | String | null   | The url the data is retrieved from. | ✔ |
| format     | String | xml | The format the expected data will be in. Currently only supports xml. |
| root          | String   | transparent    |   The root tag that the broker will look in for your xml fields. This can be a nested field  |
| autoexecute         | bool   | true      |   If the widget will fire when initially opening the template page.  |
| autoquery | Int(s,m,h) | null | If set the broker fires on a timer set by the autoquery | | |
| ttl         | Int(s,m,h)   | 0s       |   The time that the databrokers data will be held in the cache. Saves requery and data.  |
| tti        | Int(s,m,h)   | 5s       |   The time the databrokers status will stay as anything but `idle`.  |
| onsuccess         | String/Event   | null       |  The string of events the databroker will execute upon a successful query.  |
| onfail         | String/Event   | null       |   The string of events the databroker will execute upon a failed query.  |
| showexception         | bool | 'true'       |   The option to show error code popups.  |

<br/>
<br/>

## Properties
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| status          | String | `idle`  | The status of the broker, returns `error`, `success` or `idle`. |
| statusmessage   | String | null  | Returns a status message (usually from the response on an exception ). |
| statuscode      | String | null  | Returns the http status code. |
| httpstatus      | String | null  | Returns the generic message associated with the http status code. |

<br/>
<br/>

## Examples

<br/>

```xml
<DATABROKER id="UserData" url="api/users/" autoexecute="true" tti="25s" ttl="5m" root="USER"/>

<TEXT label="{UserData.username}"/>
<TEXT label="{UserData.age}"/>
<TEXT label="{UserData.gender}"/>

```
###### (*fig. a*)
A [DATABROKER] with text bound to the data packet fields(#figb).   

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/CORE-Wiki/blob/main/doc/img/DATABROKER-figa.png)
###### (*img. a*)


```xml
<USERS>
	<USER>
		<username>TheOlajos</username>
		<age>27</age>
		<gender>Male</gender>
		<occupation>Wizard</occupation>
	</USER>
</USERS>
```
###### (*fig. b*)

The datapacket the [`DATABROKER`] is expecting.

<br/>
<br/>

```xml
<TEXT label="{UserData.status}"/>
<BUTTON onclick="fire('UserData')" label="Fire!"/>
```
###### (*fig. c*)

A [`TEXT`]  widget reporting the status of the databroker, and a [`BUTTON`] calling the `fire()` event. 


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