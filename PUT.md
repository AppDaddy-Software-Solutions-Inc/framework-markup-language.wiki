![logo](https://fml.dev/assets/images/logo-125x125.png) 
## Overview

The `PUT` datasource widget is used to post data to an external HTTP data source using the standard HTTP PUT method. The widget is executed by using the  [`<id>.start`](./Event#Event-Types) event where &lt;id&gt; is the id of the `PUT` widget and/or by setting `autoexecute="true"`. If `autoexecute="true"`, the widget fires automatically whenever its url changes. Data returned from the call can be bound using the standard [`Dot Notation`](./DotNotation) binding syntax. `PUT` widgets can have multiple [`TRANSFORM`](./Transform) widgets to selectively transform data that is returned from the call. Data can be returned as JSON or XML (default).

## Usage
The `GET` widget is used to return a data package to be used and bound to within the [`FRAMEWORK`]. Curly braces {} are used to denote bindable fields that return a value.  
#### Ideals:
- To return bindable data to drive the the template.
- To populate populable widgets like [LIST] or [SELECT].

#### Restrictions:
- `GET` must return valid xml or json.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | string   | null   | The id of the widget used for databinding. | ✔ |
| url             | string | null     | The url the data is sent to. | ✔ |
| type            | string   | null   | `replace`, `lifo`, `fifo`, `append`, `prepend`. Defines the data aggregation strategy for data returned from initial and subsequent calls. `replace` (default) replaces all data after each subsequent call. `lifo` (last in first out), `fifo` (first in first out), `append` and `prepend` are all used in conjunction with the `maxrecords` attribute |
| body            | string    | null   | The outer wrapper of the posting document |
| maxrecords      | int    | 10000   | The maximum number of data rows |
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

```xml
<PUT id="P1" url="api/users/update">
    <BODY>
       <USER key="{KEY}">
         <PHONE>{PHONE}</PHONE>
       <USER>
    </BODY>
</PUT>

<INPUT id="KEY" text="Enter User Key"/>
<INPUT id="PHONE" text="Enter User Phone"/>
<BUTTON text="Submit" onclick="P1.start()"/>
```

###### Example #2

```xml
<PUT id="P2" url="api/users/update">
    <HEADERS>
      <HEADER key="content-type" value="application/json"/>
    </HEADERS>
    <BODY>
    <![CDATA[
       {"USER" : "key": "{KEY}", "phone" : "{PHONE}"}
    ]]>
    </BODY>
</PUT>

<INPUT id="KEY" text="Enter User Key"/>
<INPUT id="PHONE" text="Enter User Phone"/>
<BUTTON text="Submit" onclick="P2.start()"/>
```


## Other Widgets You May Find Useful:
- [DELETE](./DELETE)
- [GET](./GET)
- [POST](./POST)
- [Running Offline](./OFFLINE)