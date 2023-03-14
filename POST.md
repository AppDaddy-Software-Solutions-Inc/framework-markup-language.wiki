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

## Attributes :: [HttpDataSource](./HttpDataSource) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| body            | string    | null   | The outer wrapper of the posting document tags. Used as an XML tag when defining a document manually, or 

## Methods :: [HttpDataSource](./HttpDataSource) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| body            | string    | null   | The outer wrapper of the posting document tags. Used as an XML tag when defining a document manually, or attribute when creating the body automatically via a [`FORM`](./Form) |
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
