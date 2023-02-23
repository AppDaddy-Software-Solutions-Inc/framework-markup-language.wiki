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
- The `CASE` clauses happen in an ordered sequence.

Example 

```xml
<FML>
    <CENTER>
        <TRIGGER id="pop" type="multi">
            <CASE when="={pineappleonpizza} == true" call="reward.set(':pineapple:')" />
            <CASE when="={pineappleonpizza} == false" call="reward.set(':pizza:')" />
            <CASE when="=!noe({pineappleonpizza})" call="toast('Thank you for your input');" />
            <CASE when="=noe({pineappleonpizza})" call="reward.set(':angry:')" />
        </TRIGGER>
    
        <TEXT style="caption" bold="true" size="32">Settle a debate</TEXT>
        <SELECT id="pineappleonpizza" onchange="trigger('pop')">
            <OPTION value="" label=""/>
            <OPTION value="true" label="Yes"/>
            <OPTION value="false" label="No"/>
        </SELECT>
        <TEXT id="reward" size="64" value="" />
    </CENTER>
</FML>
```

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/trigger-example1.xml&amp;title=Trigger&nbsp;Example1)