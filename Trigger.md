##Overview

`TRIGGER` is called by an event and performs like a if(default), type == 'multi' / elseif, type == 'single'. Trigger takes children of CASE. 

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| Id    | String   | null     | The id of the widget used for databinding. |
| type | String | null     | Single or Multi. Single will trigger the first true case. Multi will trigger every true case. |

## Case Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| when | bool | null     | If the case is triggered, can be an eval that returns a value. |
| call | Event String | null     | A string of events that will execute once the case is true. |


<br/>



#### Table Of Contents

- [Overview](#overview)
		- [Table Of Contents](#table-of-contents)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
-To organize multiple event strings in elif or if statement chains.

#### Ideals:
-For handling multiple cases that can result in different groups of events.

#### Restrictions:
-The CASE events happen in order.



<br/>
<br/>


example of template usage

```xml
<T>
    <DATABROKER id="db1" url="https://advantagewon.appdaddy.co/api/registration/email/flexmans@hotmail.com" 
    onsuccess="set('txt', '200: OK')"
    onfail="trigger('t1');" />
    <TRIGGER id="t1">
        <CASE when="='{db1.statuscode}' == '400'" call="set('txt', '400: {db1.message}')" />
        <CASE when="='{db1.statuscode}' != '400'" call="set('txt', '{db1.statuscode}: Unexpected error from server, please try again');" />
    </TRIGGER>

    <COLUMN>
        <TEXT id="txt" value="nil" />
    </COLUMN>
</T>
```