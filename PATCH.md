![logo](https://fml.dev/assets/images/logo-125x125.png) 
## Overview

The [`PATCH`](./Patch) datasource widget is used to update a piece of data via an API endpoint using the standard HTTP PATCH method, similar to [`PUT`](./Put) but more selective and thus using less bandwidth. Like all HTTP methods, [`PATCH`](./Patch) can also return bindable response data upon succeeding. Response can be returned as JSON or XML(default).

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
        - [Example #2](#example-2-1)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
The [`PATCH`](./Patch) widget is used to make selective change to and endpoint and automatically modify a data document within a [`FORM`](./Form) using `FormField` widget `id`'s and the `<FormID>.complete()` event, or patch a manually built data document inside of the framework using `<id>.start()` on the datasource using bindings and xml tags. All HTTP datasources can have multiple [`TRANSFORM`](./Transform) widgets to selectively transform data that is *returned* from the call.
  
#### Ideals:
- To modify a specific selection of data via an api.
- To receive response data after the update task.

#### Restrictions:
- FormField IDs will be the <tags></tags> surrounding their value when `complete()` or `save()` is called on the form.

## Attributes :: [HttpDataSource](./HttpDataSource) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| body            | string    | null   | The outer wrapper of the posting document tags. Used as an XML tag when defining a document manually, or attribute when creating the body automatically via a [`FORM`](./Form) |

## Methods :: [HttpDataSource](./HttpDataSource) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|

## Examples

###### Example #1

```xml
<PATCH id="P1" url="api/users/update">
    <BODY>
       <USER key="{KEY}">
         <PHONE>{PHONE}</PHONE>
       <USER>
    </BODY>
</PATCH>

<INPUT id="KEY" text="Enter User Key"/>
<INPUT id="PHONE" text="Enter User Phone"/>
<BUTTON text="Submit" onclick="P1.start()"/>
```

###### Example #2

```xml
<PATCH id="P2" url="api/users/update">
    <HEADERS>
      <HEADER key="content-type" value="application/json"/>
    </HEADERS>
    <BODY>
    <![CDATA[
       {"USER" : "key": "{KEY}", "phone" : "{PHONE}"}
    ]]>
    </BODY>
</PATCH>

<INPUT id="KEY" text="Enter User Key"/>
<INPUT id="PHONE" text="Enter User Phone"/>
<BUTTON text="Submit" onclick="P2.start()"/>
```

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/patch-example1.xml&amp;title=PATCH&nbsp;Example1)


## Other Widgets You May Find Useful:
- [DELETE](./DELETE)
- [GET](./GET)
- [POST](./POST)
- [PUT](./PUT)
- [Running Offline](./OFFLINE)