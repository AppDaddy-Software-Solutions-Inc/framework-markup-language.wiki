![logo](https://fml.dev/assets/images/logo-125x125.png) 
## Overview

The `DELETE` datasource widget sends a standard HTTP DELETE to an external url. The widget is envoked by using the [`FIRE`](./Events) event or by setting autoexecute="true".  Data returned from the call can be bound using the standard [`Dot Notation`](./DotNotation) binding syntax. `DELETE` widgets can have multiple [`TRANSFORM`](./Transform) widgets to filter returned by the call. Data returned must be valid JSON or XML.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Properties](#properties)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
				- [(*fig. b*)](#fig-b)
				- [(*fig. c*)](#fig-c)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
The `DELETE` widget is used to send an HTTP DELETE message to the specified url. DATES calls can return data that can be bound using curly braces {}.  

#### Ideals:
- To execute and HTTP Delete on a remote URL.

#### Restrictions:
- Data returned from a `DELETE` call must be valid xml or json.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | string   | null   | The id of the widget used for databinding. | ✔ |
| url           | string | null   | The url the data is retrieved from. | ✔ |
| format     | string | xml | The format the expected data will be in. Currently only supports xml. |
| root          | string   | transparent    |   The root tag that the broker will look in for your xml fields. This can be a nested field  |
| autoexecute         | bool   | true      |   If the widget will fire when initially opening the template page.  |
| autoquery | int(s,m,h) | null | If set the broker fires on a timer set by the autoquery | | |
| ttl         | int(s,m,h)   | 0s       |   The time that the Datasources data will be held in the cache. Saves requery and data.  |
| tti        | int(s,m,h)   | 5s       |   The time the Datasources status will stay as anything but `idle`.  |
| onsuccess         | string/Event   | null       |  The string of events the Datasource will execute upon a successful query.  |
| onfail         | string/Event   | null       |   The string of events the Datasource will execute upon a failed query.  |
| showexception         | bool | 'true'       |   The option to show error code popups.  |

## Properties
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| status          | string | `idle`  | The status of the broker, returns `error`, `success` or `idle`. |
| statusmessage   | string | null  | Returns a status message (usually from the response on an exception ). |
| statuscode      | string | null  | Returns the http status code. |
| httpstatus      | string | null  | Returns the generic message associated with the http status code. |

## Examples

```xml
<DELETE id="DeleteUser" url="api/users/delete?key={KEY.value}"/>
<INPUT id="KEY" text="Enter User Key"/>
<BUTTON text="Submit" onclick="DeleteUser.Fire()"/>
```

## Other Widgets You May Find Useful:
- [GET](./GET)
- [PUT](./PUT)
- [POST](./POST)

