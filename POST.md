![logo](https://fml.dev/assets/images/logo-125x125.png) 
## Overview

The `POST` datasource widget is used to post data to an external HTTP data source using the standard HTTP POST method. The widget is executed by using the  [`id.start`](./Event#Event-Types) event where <id> is the id of the `POST' widget and/or by setting `autoexecute="true"`. If `autoexecute="true"`, the widget fires automatically whenever its url changes. Data returned from the call can be bound using the standard [`Dot Notation`](./DotNotation) binding syntax. `POST` widgets can have multiple [`TRANSFORM`](./Transform) widgets to selectively transform data that is returned from the call. Data can be returned as JSON or XML (default).

## Usage
The `POST` widget is used to automatically build a posting body within A [`FORM`] using id's, or manually inside of the framework if a `body` is specified. `POST`, like `GET`, will also create a response body that is bindable.
  
#### Ideals:
- To return bindable data to inform the user.
- To populate populable widgets like [LIST] or [SELECT].

#### Restrictions:
- Formfield IDs will be the <tags></tags> surrounding their value when `oncomplete()` or `save()` is called.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | string   | null   | The id of the widget used for databinding. | ✔ |
| url             | string | null     | The url the data is sent to. | ✔ |
| type            | string   | null   | `replace`, `lifo`, `fifo`, `append`, `prepend`. Defines the data aggregation strategy for data returned from initial and subsequent calls. `replace` (default) replaces all data after each subsequent call. `lifo` (last in first out), `fifo` (first in first out), `append` and `prepend` are all used in conjunction with the `maxrecords` attribute |
| body            | string    | null   | The outer wrapper of the posting document |
| maxrecords      | int    | 10000   | The maximum number of returned data rows to keep |
| root          | string   | transparent    |   The root tag that the broker will look in data returned. This can be a nested field  |
| autoexecute         | bool   | true      |   If the widget will fire when the template is first opened or on url change |
| autoquery | int(s,m,h) | null | If set the broker fires on a timer set by the autoquery | | |
| ttl         | int(s,m,h)   | 0s       |   `Time to Live` caches data in the local persistent `HIVE` database for the period specified. This saves requerying data that changes infrequently  |
| tti        | int(s,m,h)   | 5s       |   The time the Datasources status will stay as anything but `idle`.  |
| onsuccess       | string/Event   | null  |  The string of events the broker will execute upon a successful query.  |
| onfail          | string/Event   | null  |   The string of events the broker will execute upon a failed query.  |
| online          | bool   | true      |  If connected to the internet, the transaction executes immediately in the foreground while the user waits for it to complete. | 
| offline         | bool   | true      |  If offline="true" the transaction will be written to the persistent `HIVE` cache and executed at a future date by the [`POSTMASTER`](./POSTMASTER) service ni the background. This executes immediately if connected to the internet, otherwise, it executes as soon as the device comes back into view of the web. |

## Events
| Name            | Type   | Description |
|-----------------|--------|-------------|
| start() || Fires the databroker. Envoked in any [`EVENT`](./EVENT) string using &lt;id>.start() | |
| stop() || Stops the databroker. Envoked in any [`EVENT`](./EVENT) string using &lt;id>.stop() | |
| clear() || Clears the databroker. Envoked in any [`EVENT`](./EVENT) string using &lt;id>.clear() | |

## Properties
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| rowcount        | int    | 0 | The number of records in the data bindable |
| status          | string | `idle`  | The status of the broker, returns `error`, `success` or `idle`. |
| statusmessage   | string | null  | Returns a status message (usually from the response on an exception ). |
| statuscode      | string | null  | Returns the http status code. |
| httpstatus      | string | null  | Returns the generic message associated with the http status code. |

## Headers

The default HTTP headers for `POST`, `PUT`, `GET` and `DELETE` are as follows:

* age = '0';
* content-encoding= 'utf8';
* content-type = "application/xml";
* authorization = [`JWT TOKEN`](./Authentication#Create-a-JWT-Server-Side)

If the `<HEADERS>` element is specified, the defaults headers are omitted and replaced with those specified.

###### Example #1 

This example demonsstartes how to omit all headers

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

## Other Widgets You May Find Useful:
- [GET](./GET)
- [DELETE](./DELETE)
- [PUT](./PUT)
