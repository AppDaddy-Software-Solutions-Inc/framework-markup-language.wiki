## Overview  <!-- omit in toc -->
The [`SOCKET`](./Socket) opens a websocket between the application and an API that can both send and receive calls continuously.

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
 - [`SOCKET`](./Socket) can be used to open a two-way interactive communication session between the user's browser and a server, such as transferring a large file and receiving the percentage uploaded.

#### Restrictions: 
 - A [`SOCKET`](./Socket) should only be used when interactive communication is needed between the server and client. For fewer calls or pollable options, try [`GET`](./Get) and [`POST`](./Post) datasources.

#### Parent: 
[Datasources](./Datasources)


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | string   | null   | The id of the widget used for databinding. | ✔ |
| url             | string | null     | The url that opens the socket. | ✔ |
| root          | string   | transparent    |   The root tag that the broker will look in data returned. This can be a nested field  |
| body            | string    | null   | The outer wrapper of the posting document tags. Used as an XML tag when defining a document manually, or attribute when creating the body automatically via a [`FORM`](./Form) |
| autoexecute         | bool   | true      |   If the widget will fire when the template is first opened or on url change |
| autoquery | int(s,m,h) | null | If set the broker fires on a timer set by the autoquery | | |
| ttl         | int(s,m,h)   | 0s       |   `Time to Live` caches data in the local persistent `HIVE` database for the period specified. This saves requerying data that changes infrequently  |
| tti        | int(s,m,h)   | 5s       |   The time the Datasources status will stay as anything but `idle`.  |
| onsuccess       | string/Event   | null  |  The string of events the broker will execute upon a successful query.  |
| onfail          | string/Event   | null  |   The string of events the broker will execute upon a failed query.  |

## Events
| Name            | Type   | Description |
|-----------------|--------|-------------|
| start() || Opens the `SOCKET`. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.start() | |
| connect() || Opens the `SOCKET`. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.connect()  | |
| write(message) | string | Writes the `message` to the `SOCKET`. If the message is null, the `SOCKET` `body` is used. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.write('some text to write')  | |
| disconnect()  || Closes the `SOCKET`. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.disconnect() | |
| stop()  || Closes the `SOCKET`. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.close() | |
| clear() || Clears the `data` bindable. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.clear() | |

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
[A SOCKET for a filepicker displaying upload progress](#Examples)
```xml
    <FILEPICKER id="attach" ondismissed="b1.set(false, visible);" onstart="b1.set(true, visible);" onsuccess="post.start();" onfail="b1.set(false, visible);"/>

    <SOCKET id="post" url="api/application/license/ws?bytes={post.bytes}" onsuccess="open('resources/templates/next.xml');b1.set(false, visible);" onfail="attach.clear();set(err, 'error decoding image, please retry or enter details manually.');b1.set(false, visible);">
        <BODY>
            <Application>
                <license>0</license>
                <document_license>
                    <![CDATA[{attach.data.file}]]>
                </document_license>
            </Application>
        </BODY>
    </SOCKET>

    <CENTER>
        <BOX id="b1" visible="false" center="true" color="#40CED4D3">
            <BUSY width="100%" height="100%"/>
            <PAD top="20"/>
            <TEXT size="25" value="{post.data.message}"/>
        </BOX>
    </CENTER>
```


### Other Widgets You May Find Useful
- [Datasources](./Datasources)
- [`GET`](./Get)
- [`POST`](./Post)
- [`PUT`](./Put)