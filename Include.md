## Overview

The [`INCLUDE`](./Include) widget takes an external xml file and inserts it into the [`FRAMEWORK`](./Framework) that houses the [`INCLUDE`](./Include). It is important to remember that the widgets within an [`INCLUDE`](./Include) file must be treated as if they were written within the template, and thus must follow the FML rules, such as unique `id`'s.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [INCLUDE Attributes](#include-attributes)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
        - [(*fig. b*)](#fig-b)
        - [(*img. b*)](#img-b)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
[`INCLUDE`](./Include) is best used to insert a repeatedly used piece of FML into multiple templates, or to lower the clutter of a single template by breaking it into functional parts.

#### Ideals:
- Used to break complex templates into manageable parts.
- Used to share a set of bindings across multiple templates.
- Reuse a single file across multiple templates to reduce editing time, such as [`HEADER`](./Header)'s
- Pass in attributes using the `url`.


#### Restrictions:
- Widgets within INCLUDE should ideally not try to bind to widgets outside of itself, apart from using the url to pass in bindings.
- An INCLUDE should be treated as if its file was written within the template it is included in.
- INCLUDE should never use the same url twice within a template, unless NO id's are present within the file.

## INCLUDE Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | string | null   | The id of the widget used for databinding. It is inherited from the base ['WIDGET']||
| url | bool   | true   | The visibility of the widget.||
| ignore | bool   | true   | If the widget is included. Is not mutable once the template is loaded.||

## Examples

An XML example of a [`INCLUDE`](./Include).
 
###### (*fig. a*)
```xml
<FML>
      
</FML>
```
###### (*img. a*)
![INCLUDE Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/INCLUDE-figa.png)


## Other Widgets You May Find Useful:
- [Button](./Button)
- [Datasources](./Datasources)

