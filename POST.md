![logo](https://fml.dev/assets/images/logo-125x125.png) 
## Overview

The [`POST`](./Post) datasource widget is used to create or update data via an API endpoint using the standard HTTP POST method. Like all HTTP methods, [`POST`](./Post) can also return bindable response data upon succeeding. Data can be posted and returned as JSON or XML(default).

#### Table of Contents <!-- omit in toc -->
- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Attributes (Data Specific)](#attributes-data-specific)
- [Methods (Data Specific)](#methods-data-specific)
- [Events](#events)
- [Properties](#properties)
- [Headers](#headers)
        - [Example #1](#example-1)
        - [Example #2](#example-2)
- [Examples](#examples)
        - [Example #1](#example-1-1)
        - [(*example 2*)](#example-2-1)
        - [(*example 3*)](#example-3)
- [Properties](#properties-1)
- [Examples](#examples-1)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)


## Usage
The [`POST`](./Post) widget is used to automatically build a posting document within a [`FORM`](./Form) using `FormField` widget `id`'s and the `<FormID>.complete()` event, or inside of the framework using `<id>.start()` on the datasource and manually building the `body` from bindings and xml tags. All HTTP datasources can have multiple [`TRANSFORM`](./Transform) widgets to selectively transform data that is *returned* from the call.
  
#### Ideals:
- To create or update data via an api.
- To receive response data after a create or update task.
- To make an http post method call.

#### Restrictions:
- FormField IDs will be the <tags></tags> surrounding their value when `complete()` or `save()` is called on the form.
- If the method should be idempotent, consider the [`PUT`](./Put) widget.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | string   | null   | The id of the widget used for databinding. | ✔ |
| url             | string | null     | The url the data is sent to. | ✔ |
| body            | string    | null   | The outer wrapper of the posting document tags. Used as an XML tag when defining a document manually, or attribute when creating the body automatically via a [`FORM`](./Form) |
| maxrecords      | int    | 10000   | The maximum number of returned data rows to keep. |
| root          | string   | transparent    |   The root tag that the broker will look in data returned. This can be a nested field. |
| autoexecute         | bool   | true      |   If the widget will fire when the template is first opened or on url change. |
| autoquery | int(s,m,h) | null | If set the broker fires on a timer set by the autoquery | | |
| ttl         | int(s,m,h)   | 0s       |   `Time to Live` caches data in the local persistent database for the period specified. This saves requerying data that changes infrequently.  |
| tti        | int(s,m,h)   | 5s       |   The time the Datasources status will stay as anything but `idle`.  |
| onsuccess       | string/Event   | null  |  The string of events the broker will execute upon a successful query.  |
| onfail          | string/Event   | null  |   The string of events the broker will execute upon a failed query.  |
| online          | bool   | true      |  If connected to the internet, the transaction executes immediately in the foreground while the user waits for it to complete. | 
| offline         | bool   | true      |  If offline="true" the transaction will be written to the persistent `HIVE` cache and executed at a future date by the [`POSTMASTER`](./POSTMASTER) service in the background. This executes immediately if connected to the internet, otherwise, it executes as soon as the device comes back into view of the web. |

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

Theis example demonstrates sending a single content-type header and authorization header set to the current [`Json Web Token`](./Authentication#Create-a-JWT-Server-Side)

```xml
<HEADERS>
  <HEADER id="content-type" value="application/json"/>
  <HEADER id="authorization" value="Bearer {SYSTEM.jwt}"/>
</HEADERS>

```

## Examples

###### Example #1

This example demonstrates a simple posting to an endpoint using the data collected from the INPUT values prior to hitting the SUBMIT button. 

```xml
<POST id="P1" url="api/users">
 <BODY>
   <USER>
     <name>{username}</name>
     <age>{age}</age>
     <gender>{gender}</gender>
   </USER>
 </BODY>
</POST>

<INPUT id="username"/>
<INPUT id="age"/>
<INPUT id="gender"/>

<BUTTON onclick="P1.post()" label="Submit!"/>
```
The following posting body is sent to api/users.

```xml
<USER>
 <name>Joe Test<name>
 <age>20<age>
 <gender>male<gender>
</USER>
```

###### (*example 2*)

This example demonstrates a single post tied to a form.

```xml
<POST id="P1" url="api/users/" root="ROOT">

<FORM post="F1" post="P1"/>
 <INPUT id="username"/>
 <INPUT id="age"/>
 <INPUT id="gender"/>
</FORM>

<BUTTON onclick="F1.complete()" label="Save the Form!"/>
```
When the form is completed, the following posting body is submitted to /api/users.

```xml
<ROOT>
 <username>Joe Test<username>
 <age>20<age>
 <gender>male<gender>
</ROOT>
```

###### (*example 3*)

This example demonstrates a 2 posts tied to a single form. Post P1 has the uses the form default posting body and post P2 has a custom body.

```xml
<POST id="P1" url="http://someothersite.com/api/users/" root="USER">
<POST id="P2" url="api/users/">
   <BODY>
     <PERSON username="{username}" age="{username}" male="=({gender} = 'm' ? true : false)"/>
   </BODY>
</POST>

<FORM post="P1,P2"/>
 <INPUT id="username"/>
 <INPUT id="age"/>
 <INPUT id="gender"/>
</FORM>

<BUTTON onclick="F1.complete()" label="Save the Form!"/>
```

When the form is completed, the following posting body is submitted to http://someothersite.com/api/users/.

```xml
<USER>
 <username>Joe Test<username>
 <age>20<age>
 <gender>male<gender>
</USER>
```
and the following body is sent to api/users.
```xml
<PERSON username="Joe Test" age="20" male="true"/>
```

## Properties
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| status          | string | `idle`  | The status of the broker, returns `error`, `success`, `idle`, or `exception`. |
| statuscode      | string | null  | Returns the http status code. |
| httpstatus      | string | null  | Returns the generic message associated with the http status code. |

## Examples

```xml
<POST id="P1" url="api/users/" tti="25s" body="USER"/>
<POST id="P2" url="http://someotherwebsite/api/users/" tti="25s" body="USER"/>
<BUTTON onclick="complete('saveform')" label="Save Form!"/>
<FORM id="saveform" post="P1,P2">
  <INPUT id="username"/>
  <INPUT id="age"/>
  <INPUT id="gender"/>
</FORM>
```

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/post-example1.xml&amp;title=POST&nbsp;Example1)

## Other Widgets You May Find Useful:
- [GET](./GET)
- [DELETE](./DELETE)
- [PUT](./PUT)
- [PATCH](./PATCH)
