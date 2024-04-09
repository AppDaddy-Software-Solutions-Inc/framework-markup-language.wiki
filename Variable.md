## Overview

The `VARIABLE`/`VAR` widget is a purely functional widget that holds a bindable value.

#### Restrictions:
- It is important to be cautious of the navigation stack as VARs are disposed with their template framework and hold values if the page is still open even if behind the current navigation.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id    | string   | null     | The id of the widget used for databinding. | ✔️ |
| value  | int  | null     | The value of the variable, can be an eval that returns a value. | ✔️ |
| onchange  | string | null     | A string of events that will execute AFTER the value has changed. | |
| global | bool | false | Sets if the var is accessible across all templates. | |
| return | string | null | When the current scope is popped (ex: on back()) this creates a VAR in the new scope with an id of the string | |

## Examples

###### (*fig. a*)
`VAR` used to hold a selection state and a calculated value 
```xml
<FML>
     
</FML>

```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/variable-example1.xml)

## Other Widgets You May Find Useful:
- [Databinding](./Databinding-Basics)
- [`Events`](./Event)
- [`LIST`](./List)
- [`TABLE`](./Table)

