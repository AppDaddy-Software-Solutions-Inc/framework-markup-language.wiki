## Overview

The [`FIELD`](./Field) widget creates an empty value container to be added into the FORM during autobuild and autoposting as well as validation and alarming.

#### Table of Contents <!-- omit in toc -->
- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes :: FormField (inherited attributes)](#attributes--formfield-inherited-attributes)
- [Entry Attributes](#entry-attributes)
- [Style Attributes](#style-attributes)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
  - [Other Pages You May Find Useful:](#other-pages-you-may-find-useful)

## Usage
- Allow a value to interact with FORM.

#### Ideals:
- Set values in a form.
- Useful in any template with a FORM where FORM behaviors are needed.

#### Restrictions:
- Outside of a FORM, use [VAR](./Variable).

## Attributes :: [FormField](./FormField) (inherited attributes)
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| id | event | null | The string of events executed on value change. | |
| onchange | event | null | The string of events executed on value change. | |
| error | bool | null | The evaluation to determine if the error state is triggered. | |
| errortext | String | null | The error text displayed when the fields `error` is true. | |
| value | String | null | The value of the field. | |
| defaultvalue | String | null | The value of the field if no fill data or value is set. | |
| mandatory | bool | false | If the value must not be null, the field will trigger an error when trying to validate, complete, or save the form.| |
| post | bool | true | If the field will post to the FORM. | |
| alarming | bool | false | If field has an alarm going off, at the widget, alarm, or FORM level. | |
| dirty | bool | false | If the fields value has been saved. | |
| touched | bool | false | If the field has been touched by the user. | |

## Examples

###### (*fig. a*)
A field taking in data to be posted. 
```xml
``` 

###### (*img. a*)
![INPUT Example](https://fml.dev/images/docs/INPUT-figa.png)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/input-example1.xml)

### Other Pages You May Find Useful:
- [`ALARM`](./Alarm)
- [`FORM`](./Form)
- [`SELECT`](./Select)
- [`TYPEAHEAD`](./Typeahead)