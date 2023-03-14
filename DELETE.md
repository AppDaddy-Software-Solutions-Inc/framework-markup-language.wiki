![logo](https://fml.dev/assets/images/logo-125x125.png) 
## Overview

The [`DELETE`](./Delete) datasource widget is used to delete data via an API endpoint using the standard HTTP DELETE method.  Like all HTTP methods, [`DELETE`](./Delete) can also return bindable response data upon succeeding. Response can be returned as JSON or XML(default).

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
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
The [`DELETE`](./Delete) widget is used to send an HTTP DELETE message to the specified url. [`DELETE`](./Delete) upon succeeding can return data that can be bound using curly braces {}.  

#### Ideals:
- To remove data in its entirety from an API endpoint.
- To execute and HTTP Delete on a remote URL.

#### Restrictions:
- Data returned from a [`DELETE`](./Delete) call must be valid xml or json.
- [`DELETE`](./Delete) removes both the tag and the value of data, up to the entire document depending on the configuration of the API. If removing the values of a data package is desired, a [`POST`](./Post) or [`PUT`](./Put) can be used.

## Attributes :: [HttpDataSource](./HttpDataSource) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| body            | string    | null   | The outer wrapper of the posting document tags. Used as an XML tag when defining a document manually, or attribute when creating the body automatically via a [`FORM`](./Form) |

## Methods :: [HttpDataSource](./HttpDataSource) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|

## Examples

```xml
<DELETE id="D1" url="api/users/delete?key={KEY.value}"/>
<INPUT id="KEY" text="Enter User Key"/>
<BUTTON text="Submit" onclick="D1.start()"/>
```

## Other Widgets You May Find Useful:
- [GET](./GET)
- [PUT](./PUT)
- [PATCH](./PATCH)
- [POST](./POST)

