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

## Attributes :: [HttpDataSource](./HttpDataSource) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| autoexecute     | bool       | true     |   If the widget will fire when the template is first opened or on url change |
| autoquery       | int(s,m,h) | 0s | If set the broker fires on a timer set by the autoquery | | |
| refresh         | boolean    | false     | If set to true, a UUID is appended to the query string on each and every call forcing the browser to requery rather than retrieving the file from cache | |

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

