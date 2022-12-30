## Overview  <!-- omit in toc -->
The [`SSE`](./SSE) opens a connection between the application and an API that receives server side events notifications asynchronously.

#### Table of Contents <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
		- [Parent:](#parent)
		- [Children:](#children)
- [Widget Attributes](#widget-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*fig. b*)](#fig-b)
- [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`SOCKET`](./Socket) datasource is used to open a websocket within the application. [`SOCKET`](./Socket) opens a two-way interactive communication session between the user's browser and a server without the need to poll the server for a response.

#### Ideals:
 - [`SSE`](./SSE) can be used to open a uni-directional channel between the user's browser and a server.

#### Restrictions: 
 - A [`SSE`](./SSE) should only be used when interactive communication is needed between the server and client. For fewer calls or pollable options, try [`GET`](./Get) and [`POST`](./Post) datasources.

#### Parent: 
[Datasources](./Datasources)


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | string   | null   | The id of the widget used for databinding. | ✔ |
| url             | string | null     | The url that opens the server side event connection. | ✔ |
| messagetypes | string | "message" | A comma seperated string specifying the valid message types to trap (web only). |  |
| autoexecute         | bool   | true      |   If the widget will fire when the template is first opened or on url change |
| ttl         | int(s,m,h)   | 0s       |   `Time to Live` caches data in the local persistent `HIVE` database for the period specified. This saves requerying data that changes infrequently  |
| tti        | int(s,m,h)   | 5s       |   The time the Datasources status will stay as anything but `idle`.  |
| onsuccess       | string/Event   | null  |  The string of events the broker will execute upon a successful query.  |
| onfail          | string/Event   | null  |   The string of events the broker will execute upon a failed query.  |

## Events
| Name            | Type   | Description |
|-----------------|--------|-------------|
| start() || Fires the datasource. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.start() | |
| stop() || Stops the datasource. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.stop() | |
| clear() || Clears the datasource. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.clear() | |

## Properties
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| rowcount        | int    | 0 | The number of records in the data bindable |
| status          | string | `idle`  | The status of the broker, returns `error`, `success` or `idle`. |
| statusmessage   | string | null  | Returns a status message (usually from the response on an exception ). |
| statuscode      | string | null  | Returns the http status code. |
| httpstatus      | string | null  | Returns the generic message associated with the http status code. |

## Headers

The default HTTP headers are as follows:

* age = '0';
* content-encoding= 'utf8';
* content-type = "application/xml";
* authorization = [`JWT TOKEN`](./Authentication#Create-a-JWT-Server-Side)

If the `<HEADERS>` element is specified, the defaults headers are omitted and replaced with those specified.

###### Example #1 

This example demonstrates how to omit all headers.

```xml
<HEADERS/>
```

## Examples


###### (*fig. a*)
```xml
<SSE id="sse1" autoexecute="true" url="https://sse.dev/test" messagetypes="put,post,message"/>
<TEXT label="=todate({sse1.data.now})"/>
```
![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/sse-example1.xml?title=Server&nbsp;Side&nbsp;Events&nbsp;Example1)

### Other Widgets You May Find Useful
- [Datasources](./Datasources)
- [`WEBSOCKET`](./WebSocket)
