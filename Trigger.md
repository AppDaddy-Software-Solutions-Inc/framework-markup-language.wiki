## Overview

`TRIGGER` is called by an event and performs like a if(default), type == 'multi' / elseif, type == 'single'. Trigger takes children of CASE. 

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id    | string   | null     | The id of the widget used for databinding. |
| type | string | multi     | `single` or `multi`. Single will trigger the first true case. Multi will trigger every true case. |

## Case Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| when | bool | null     | If the case is triggered, can be an eval that returns a value. |
| call | Event String | null     | A string of events that will execute once the case is true. |

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Attributes](#attributes)
- [Case Attributes](#case-attributes)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)

## Usage
- To organize and simplify multiple event strings in elif or if statement chains.

#### Ideals:
- For handling multiple cases that can result in different groups of events.
- For handling single cases with many possible outcomes and would be cumbersome as an inline ternary operator evaluation.

#### Restrictions:
- The CASE events happen in an ordered sequence.

Example 

```xml
<FML>
    <GET id="db1" url="https://test.appdaddy.co/api/registration/email/appdaddy@appdaddy.co" 
    onsuccess="txt.set('Success: 200 - OK')"
    onfail="trigger('t1');" />
    <TRIGGER id="t1" type="single">
        <CASE when="={db1.statuscode} == 400" call="txt.set('400 Bad Request to Server: {db1.message}')" />
        <CASE when="={db1.statuscode} == 500" call="txt.set('500 Server had an internal error: {db1.message}');" />
        <CASE when="true" call="txt.set('{db1.statuscode}: Unknown error returned from API');" />
    </TRIGGER>

    <COLUMN>
        <TEXT id="txt" value="" />
    </COLUMN>
</FML>
```

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/trigger-example1.xml?title=Trigger&nbsp;Example1)