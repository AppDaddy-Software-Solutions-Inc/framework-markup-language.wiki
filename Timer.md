## Overview

The `TIMER` widget is used to fire a set of events after an elapsed period of time.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes :: BaseWidget (inherited attributes)](#attributes--basewidget-inherited-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage

#### Ideals:

#### Restrictions:

## Attributes :: [BaseWidget](./BaseWidget) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| enabled   | boolean  | true | Enables / Disables the timer | false
| action    | string   | null | A string of events that will execute AFTER the timer has elapsed. | true
| frequency | integer  | null | Specifies the time in milliseconds between timer action. Can alos be expressed in seconds by appending s onto the value (10s) | true

## Examples

###### (*fig. a*)
`VAR` used to hold a selection state and a calculated value 
```xml
<FML>
    <TIMER id="t1" action="toast('welcome')" frequency="5s"/>
</FML>

```


![logo](https://fml.dev/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/timer-example1.xml&amp;title=Timer&nbsp;Example1)

## Other Widgets You May Find Useful:
- [Databinding](./Databinding-Basics)
- [`Events`](./Event)
