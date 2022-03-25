## Overview

The `POST` widget contains a posting URL and builds a posting body to send data payloads.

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
The `POST` widget is used to automatically build a posting body within A [`FORM`] using id's, or manually inside of the framework if a `body` is specified. `POST`, like `GET`, will also create a response body that is bindable.
  
#### Ideals:
- To return bindable data to inform the user.
- To populate populable widgets like [LIST] or [SELECT].

#### Restrictions:
- Formfield IDs will be the <tags></tags> surrounding their value when `oncomplete()` or `save()` is called.

<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | String   | null   | The id of the widget used for databinding. |
| url           | String | null   | The url the data is sent to. |
| format     | String | xml | The format the expected data will be in. Supports `xml`, `json`. |
| type           | String   | null   | The type of the posting document. |
| method          | String  | null   | `post`, `put`, `email`, `unknown`. |
| body          | String    | null   | The outer wrapper of the posting document |
| contentType           | String   |   |   .  |
| tti        | Int(s,m,h)   | 5s       |   The time the databrokers status will stay as anything but `idle`.  |
| onsuccess         | String/Event   | null       |  The string of events the broker will execute upon a successful query.  |
| onfail         | String/Event   | null       |   The string of events the broker will execute upon a failed query.  |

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
<POSTBROKER id="SaveData" url="api/users/" tti="25s" body="USER"/>
<BUTTON onclick="complete('saveform')" label="Save Form!"/>
<FORM id="saveform">
	<PAGE>
<INPUT id="username"/>
<INPUT id="age"/>
<INPUT id="gender"/>
	</PAGE>
</FORM>
```
###### (*fig. a*)
An automatically built `POST` widget with a sample form that will submit oncomplete.   

<br/>
<br/>


```xml
	<USER>
		<username>Value</username>
		<age>Value</age>
		<gender>Value</gender>
	</USER>
```
###### (*fig. b*)

The datapacket the [`POSTBROKER`] will build automatically based on the example above. Value is a placeholder for the value the user enters into the [`INPUT`] widgets.

<br/>
<br/>

```xml
<POSTBROKER id="UserSave">
	<USER>
		<username>{username}</username>
		<age>{age}</age>
		<gender>{gender}</gender>
	</USER>
</POSTBROKER>
```
###### (*fig. c*)

A user defined [`POSTBROKER`] tied to the fields in the above example [`FORM`]. 


```xml
<TABLE id="devicetable" databroker="device" oncomplete="alert('success', 'Save Complete', 'Device Updated')">
	<DATAROW>
		<POSTBROKER id="save" url="/api/execute/DeviceUpdate">
			<BODY>
				<PARAMETERS>
				<bit></bit>
					<device_description>{device_description}</device_description>
					<device_key>{device_key}</device_key>
					<onoff></onoff>
				</PARAMETERS>
			</BODY>
		</POSTBROKER>
		<POSTBROKER id="save01" url="/api/execute/DeviceUpdate">
			<BODY>
				<PARAMETERS>
					<bit>1</bit>
					<device_description>{device_description}</device_description>
					<device_key>{device_key}</device_key>
					<onoff>{device_status_bit01}</onoff>
				</PARAMETERS>
			</BODY>
		</POSTBROKER>
		<POSTBROKER id="save02" url="/api/execute/DeviceUpdate">
			<BODY>
				<PARAMETERS>
					<bit>2</bit>
					<device_description>{device_description}</device_description>
					<device_key>{device_key}</device_key>
					<onoff>{device_status_bit02}</onoff>
				</PARAMETERS>
			</BODY>
		</POSTBROKER>
	</DATAROW>
```
###### (*fig. d*)

A large example of multiple user built [`POSTBROKER`] widgets defined in the [`DATAROW`] of a [`TABLE`].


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
## Properties
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| status          | String | `idle`  | The status of the broker, returns `error`, `success`, `idle`, or `exception`. |
| statuscode      | String | null  | Returns the http status code. |
| httpstatus      | String | null  | Returns the generic message associated with the http status code. |

<br/>
<br/>

## Examples

<br/>

```xml
<POSTBROKER id="SaveData" url="api/users/" tti="25s" body="USER"/>
<BUTTON onclick="complete('saveform')" label="Save Form!"/>
<FORM id="saveform">
	<PAGE>
<INPUT id="username"/>
<INPUT id="age"/>
<INPUT id="gender"/>
	</PAGE>
</FORM>
```
###### (*fig. a*)
An automatically built [POSTBROKER] with a sample form that will submit oncomplete.   

<br/>
<br/>


```xml
	<USER>
		<username>Value</username>
		<age>Value</age>
		<gender>Value</gender>
	</USER>
```
###### (*fig. b*)

The datapacket the [`POSTBROKER`] will build automatically based on the example above. Value is a placeholder for the value the user enters into the [`INPUT`] widgets.

<br/>
<br/>

```xml
<POSTBROKER id="UserSave">
	<USER>
		<username>{username}</username>
		<age>{age}</age>
		<gender>{gender}</gender>
	</USER>
</POSTBROKER>
```
###### (*fig. c*)

A user defined [`POSTBROKER`] tied to the fields in the above example [`FORM`]. 


```xml
<TABLE id="devicetable" databroker="device" oncomplete="alert('success', 'Save Complete', 'Device Updated')">
	<DATAROW>
		<POSTBROKER id="save" url="/api/execute/DeviceUpdate">
			<BODY>
				<PARAMETERS>
				<bit></bit>
					<device_description>{device_description}</device_description>
					<device_key>{device_key}</device_key>
					<onoff></onoff>
				</PARAMETERS>
			</BODY>
		</POSTBROKER>
		<POSTBROKER id="save01" url="/api/execute/DeviceUpdate">
			<BODY>
				<PARAMETERS>
					<bit>1</bit>
					<device_description>{device_description}</device_description>
					<device_key>{device_key}</device_key>
					<onoff>{device_status_bit01}</onoff>
				</PARAMETERS>
			</BODY>
		</POSTBROKER>
		<POSTBROKER id="save02" url="/api/execute/DeviceUpdate">
			<BODY>
				<PARAMETERS>
					<bit>2</bit>
					<device_description>{device_description}</device_description>
					<device_key>{device_key}</device_key>
					<onoff>{device_status_bit02}</onoff>
				</PARAMETERS>
			</BODY>
		</POSTBROKER>
	</DATAROW>
```
###### (*fig. d*)

A large example of multiple user built [`POSTBROKER`] widgets defined in the [`DATAROW`] of a [`TABLE`].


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