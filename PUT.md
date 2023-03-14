![logo](https://fml.dev/assets/images/logo-125x125.png) 
## Overview

The [`PUT`](./Put) datasource widget is used to create or update data via an API endpoint using the standard HTTP PUT method. Like all HTTP methods, [`PUT`](./Put) can also return bindable response data upon succeeding. Response can be returned as JSON or XML(default).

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
The [`PUT`](./Put) widget is used to make an idempotent put call and put and automatically built a data document within a [`FORM`](./Form) using `FormField` widget `id`'s and the `<FormID>.complete()` event, or put a manually built data document inside of the framework using `<id>.start()` on the datasource using bindings and xml tags. All HTTP datasources can have multiple [`TRANSFORM`](./Transform) widgets to selectively transform data that is *returned* from the call.
  
#### Ideals:
- To create or update data via an api.
- To receive response data after a create or update task.
- To make an http put method call that is idempotent.

#### Restrictions:
- FormField IDs will be the <tags></tags> surrounding their value when `complete()` or `save()` is called on the form.
- If the method should not be idempotent, consider the [`POST`](./Post) widget.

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

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/put-example1.xml&amp;title=PUT&nbsp;Example1)


## Other Widgets You May Find Useful:
- [DELETE](./DELETE)
- [GET](./GET)
- [POST](./POST)
- [PATCH](./PATCH)
- [Running Offline](./OFFLINE)