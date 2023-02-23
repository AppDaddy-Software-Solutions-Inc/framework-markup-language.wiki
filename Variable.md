## Overview

The `VARIABLE`/`VAR` widget is a purely functional widget that holds a bindable value.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
- For repeated values within the template, such as a color applied to all buttons.
- In conjunction with events to create a reactive UI.
- As a switch to check values coming in from a Datasource. 

#### Ideals:
- Use as a mutable, bindable piece of data.
- Use to organize important values at the top of the template
- Use to locally scope values within widgets such as [`LIST`](./List) Items or [`TABLE`](./Table) Rows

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
    <CENTER>
        <BOX layout="row" expand="false" width="250" halign="between" color="{THEME.onprimary}" radius="20">
            <BTN type="={tab} == 1 ? elevated : outlined" label="Tab 1" onclick="tab.set(1)" />
            <BTN type="={tab} == 2 ? elevated : outlined" label="Tab 2" onclick="tab.set(2)" />
            <BTN type="={tab} == 3 ? elevated : outlined" label="Tab 3" onclick="tab.set(3)" />
        </BOX>
        <BOX width="200" height="100" center="true">
            <PAD top="20" />
            <TEXT visible="=!noe({tab})" value="Selected Tab: **{tab}**" />
            <PAD top="10" />
            <TEXT visible="=!noe({tab})" value="Swapped Tabs: **{count}**" />
        </BOX>
    </CENTER>
</FML>

```


![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/variable-example1.xml&amp;title=Variable&nbsp;Example1)

## Other Widgets You May Find Useful:
- [Databinding](./Databinding-Basics)
- [`Events`](./Event)
- [`LIST`](./List)
- [`TABLE`](./Table)

