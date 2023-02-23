## Overview

The `LOG` widget is a purely functional widget that manages the system and session logs.

## Usage
- For reading, writing and exporting to the session log

#### Ideals:

#### Restrictions:

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id    | string   | null     | The id of the widget used for databinding. |
| value  | int  | null     | The value of the variable, can be an eval that returns a value. |
| onchange  | string | null     | A string of events that will execute AFTER the value has changed. |
| global | bool | false | Sets if the var is accessible across all templates. |

## Examples

###### Example #1
A `VAR` being set by a `FORM`s `oncomplete`, and `ICON` returning a color based on that value. 
```xml
<BUTTON onclick="LOG.export('html',false)">
   <ICON icon="description" size="24" color="black" />
   <PAD right="5"/>
   <TEXT size="14" label="Export Session Log"/>
</BUTTON>
```
![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/log-example1.xml&amp;title=Log&nbsp;Example1)

## Other Widgets You May Find Useful:
- [Databinding](./Databinding-Basics)
- [`Events`](./Event)
