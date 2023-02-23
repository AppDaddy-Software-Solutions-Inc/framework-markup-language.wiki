![logo](https://fml.dev/assets/images/logo-125x125.png) 
## Overview

The [`GET`](./Get) datasource widget is used to retrieve bindable data from an API endpoint using a standard HTTP GET method. The widget is executed by using the  [`id.start`](./Event#Event-Types) event where <id> is the id of the [`GET`](./Get) widget and/or by setting `autoexecute` to `true`. If `autoexecute="true"`, the widget fires automatically when the [`TEMPLATE`](./Template) is first opened. Data returned from the call can be bound using the standard [`Dot Notation`](./DotNotation) binding syntax. [`GET`](./Get) widgets can have multiple [`TRANSFORM`](./Transform) widgets to selectively transform data which is returned from the call. Response can be returned as JSON or XML (default).

#### Table of Contents <!-- omit in toc -->
- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Attributes (Data Specific)](#attributes-data-specific)
- [Methods (Data Specific)](#methods-data-specific)
- [Events](#events)
- [Headers](#headers)
				- [Example #1](#example-1)
				- [Example #2](#example-2)
- [Examples](#examples)
				- [Example #1](#example-1-1)
				- [*fig. a*](#fig-a)
				- [(*fig. b*)](#fig-b)
				- [(*fig. c*)](#fig-c)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)


## Usage
The [`GET`](./Get) widget is used to return a data package to be used and bound to within the [`FRAMEWORK`](./Framework). Curly braces {} are used to denote bindable fields that return a value.  
#### Ideals:
- To return bindable data to drive the the template.
- To populate populable widgets like [`LIST`](./List) or [`SELECT`](./Select).

#### Restrictions:
- [`GET`](./Get) must return valid xml or json.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | string       | null     | The id of the widget used for databinding. | ✔ |
| url             | string       | null     | The url the data is sent to. | ✔ |
| autoexecute     | bool         | true     |   If the widget will fire when the template is first opened or on url change |
| autoquery       | int(s,m,h)   | 0s | If set the broker fires on a timer set by the autoquery | | |
| refresh         | boolean | false     | If set to true, a UUID is appended to the query string on each and every call forcing the browser to requery rather than retrieving the file from cache | |
| tti             | int(s,m,h)   | 5s       |   The time the Datasources status will stay as anything but `idle`.  |
| onsuccess       | string | null  |  The string of events the broker will execute upon a successful query.  |
| onfail          | string | null  |   The string of events the broker will execute upon a failed query.  |
| status          | string | `idle`  | The status of the broker, returns `error`, `success` or `idle`. |
| statusmessage   | string | null    | Returns a status message (usually from the response on an exception ). |
| statuscode      | string | null    | Returns the http status code. |
| httpstatus      | string | null    | Returns the generic message associated with the http status code. |

## Attributes (Data Specific)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| **data**        | List of `item` where `item` is a Map<String, String> or another List of `item` |   | If the response is encoded as valid json or xml it is deserialized and addressable using [`DOTNOTATION`](./Databinding)   |
| queueType       | string   | replace   | `replace`, `lifo`, `fifo`, `append`, `prepend`. Defines the data aggregation strategy for data returned from initial and subsequent calls. `replace` (default) replaces all data after each subsequent call. `lifo` (last in first out), `fifo` (first in first out), `append` and `prepend` are all used in conjunction with the `maxrecords` attribute |
| maxrecords      | int    | 10000   | The maximum size `data` can grow to. This works in concert with `queueType` above |
| root            | string   | |   The root tag that defines the repeatable items in `data`. This can be a nested field. If not specified, the list is segmented by the first repeatable element found in the data set  |
| ttl             | int(s,m,h)   | 0s       |   `Time to Live` caches data in the local persistent `HIVE` database for the period specified. This saves requerying data that changes infrequently  |
| rowcount        | int    | 0       | The number of records in `data` |

## Methods (Data Specific)
| Name            | Type   | Description |
|-----------------|--------|-------------|
| clear() || Clears `data`. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.clear() | |
| add(jsonOrXml, index) | string, int | Deserializes the jsonOrXml string and adds it to the end of `data` or at position `index` if specified. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.add(jsonOrXml, index) | |
| remove(index) | int | Removes the last item from `data` or from position `index` if specified. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.remove(index) | |
| reverse() |  | Reverses `data`. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.reverse() | |

## Events

| Name            | Type   | Description |
|-----------------|--------|-------------|
| start() || Fires the databroker. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.start() | |
| stop() || Stops the databroker. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.stop() | |

## Headers

The default HTTP headers for [`POST`](./Post), [`PUT`](./Put), [`GET`](./Get) and [`DELETE`](./Delete) are as follows:

* age = '0';
* content-encoding= 'utf8';
* content-type = "application/xml";
* authorization = [`JWT TOKEN`](./Authentication#Create-a-JWT-Server-Side)

If the `<HEADERS>` element is specified, the defaults headers are omitted and replaced with those specified.

###### Example #1 

This example demonstrates how to omit all headers

```xml
<HEADERS/>
```
###### Example #2 

This example demonstrates sending a single content-type header and authorization header set to the current [`Json Web Token`](./Authentication#Create-a-JWT-Server-Side)

```xml
<HEADERS>
  <HEADER id="content-type" value="application/json"/>
  <HEADER id="authorization" value="Bearer {SYSTEM.jwt}"/>
</HEADERS>

```

## Examples

###### Example #1

```xml
<GET id="UserData" url="api/users/" autoexecute="true" tti="25s" ttl="5m" root="USER"/>

<TEXT label="{UserData.data.username}"/>
<TEXT label="{UserData.data.age}"/>
<TEXT label="{UserData.data.gender}"/>
```
###### *fig. a*
A `GET` with text bound to the data packet fields(#figb).   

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

The data the [`GET`](./Get) is expecting.

```xml
<TEXT label="{UserData.status}"/>
<BUTTON onclick="UserData.start()" label="Fire!"/>
```
###### (*fig. c*)

A [`TEXT`](./Text) widget reporting the status of the [`GET`](./Get) widget, and a [`BUTTON`](./Button) calling the `start()` event. 

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/get-example1.xml&amp;title=GET&nbsp;Example1)

## Other Widgets You May Find Useful:
- [DELETE](./DELETE)
- [PATCH](./PATCH)
- [PUT](./PUT)
- [POST](./POST)

