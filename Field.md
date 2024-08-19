## Overview

The [`FIELD`](./Field) widget creates a simple field inside of a `<FORM/>`. '<FIELD/>' has no corresponding view (invisible) unless it is backed by a plugin [`<PACKAGE/>`](./Package). 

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
| plugin | String |  | If specified, the field is created as a `<WIDGET/>` | |

## Examples

###### (*fig. a*)
A field taking in data to be posted. 
```xml
``` 
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/input-example1.xml)

### Other Pages You May Find Useful:
- [`ALARM`](./Alarm)
- [`FORM`](./Form)
- [`PACKAGE`](./Package)
- [`WIDGET`](./Widget)
- [`SELECT`](./Select)
- [`TYPEAHEAD`](./Typeahead)