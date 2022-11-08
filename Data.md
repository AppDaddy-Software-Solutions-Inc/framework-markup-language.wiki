![logo](https://fml.dev/assets/images/logo-125x125.png) 
## Overview
The `DATA` datasource widget can be used standalone to store static data. I can also be linked to another datasource element directly by specifying the source datasource by is `id` in its `data` attribute or indirectly by nested it inside of another datasource. When its parent's data (if specified) changes, that data is fed to the `DATA` datasource automatricallyt and transformed and aggregated accordingly.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
- [Examples](#examples)
  - [Example #1](#example-1)
  - [Example #2](#example-2)
## Usage
The `DATA` datasource widget is used to extract a set or subset of data from its parent datasource and transform that data through the use of the [`TRANSFORM`](./TRANSFORM) widget. Data can also be aggregated based on the `type` attribute.

#### Ideals:
 - to manipulate data.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | string   | null   | The id of the widget used for databinding. | ✔ |
| url             | string | null     | The url the data is sent to. | ✔ |
| type            | string   | null   | `replace`, `lifo`, `fifo`, `append`, `prepend`. Defines the data aggregation strategy for data returned from initial and subsequent calls. `replace` (default) replaces all data after each subsequent call. `lifo` (last in first out), `fifo` (first in first out), `append` and `prepend` are all used in conjunction with the `maxrecords` attribute |
| body            | string    | null   | The outer wrapper of the posting document |
| maxrecords      | int    | 10000   | The maximum number of data rows |
| root          | string   | transparent    |   The root tag that the broker will look in data returned. This can be a nested field  |
| autoexecute         | bool   | true      |   If the widget will fire when the template is first opened or on url change |
| autoquery | int(s,m,h) | null | If set the broker fires on a timer set by the autoquery | | |
| ttl         | int(s,m,h)   | 0s       |   `Time to Live` caches data in the local persistent `HIVE` database for the period specified. This saves requerying data that changes infrequently  |
| tti        | int(s,m,h)   | 5s       |   The time the Datasources status will stay as anything but `idle`.  |
| onsuccess       | string/Event   | null  |  The string of events the broker will execute upon a successful query.  |
| onfail          | string/Event   | null  |   The string of events the broker will execute upon a failed query.  |
| online          | bool   | true      |  If connected to the internet, the transaction executes immediately in the foreground while the user waits for it to complete. | 
| offline         | bool   | true      |  If offline="true" the transaction will be written to the persistent `HIVE` cache and executed at a future date by the [`POSTMASTER`](./POSTMASTER) service ni the background. This executes immediately if connected to the internet, otherwise, it executes as soon as the device comes back into view of the web. |

## Events
| Name            | Type   | Description |
|-----------------|--------|-------------|
| clear() || Clears the databroker. Envoked in any [`EVENT`](./EVENT) string using &lt;id>.clear() | |

## Properties
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| rowcount        | int    | 0 | The number of records in the data bindable |
| status          | string | `idle`  | The status of the broker, returns `error`, `success` or `idle`. |
| statusmessage   | string | null  | Returns a status message (usually from the response on an exception ). |
| statuscode      | string | null  | Returns the http status code. |
| httpstatus      | string | null  | Returns the generic message associated with the http status code. |


## Examples

### Example #1

The following snippet demonstrates a static `DATA` element used to store information for use in the [`SELECT`](./SELECT) element.

```xml
<FML title="Isaac test">
<COLUMN>    
    <DATA id="MONTHS" root="SET.MONTH">
        <VALUE>
        <![CDATA[
        <SET>
            <MONTH>
                <monthno>1</monthno>
                <month>January</month>
            </MONTH>
            <MONTH>
                <monthno>2</monthno>
                <month>February</month>
            </MONTH>
            <MONTH>
                <monthno>3</monthno>
                <month>March</month>
            </MONTH>
            <MONTH>
                <monthno>4</monthno>
                <month>April</month>
            </MONTH>
            <MONTH>
                <monthno>5</monthno>
                <month>May</month>
            </MONTH>
            <MONTH>
                <monthno>6</monthno>
                <month>June</month>
            </MONTH>
            <MONTH>
                <monthno>7</monthno>
                <month>July</month>
            </MONTH>
            <MONTH>
                <monthno>8</monthno>
                <month>August</month>
            </MONTH>
            <MONTH>
                <monthno>9</monthno>
                <month>September</month>
            </MONTH>
            <MONTH>
                <monthno>10</monthno>
                <month>October</month>
            </MONTH>
            <MONTH>
                <monthno>11</monthno>
                <month>November</month>
            </MONTH>
            <MONTH>
                <monthno>12</monthno>
                <month>December</month>
            </MONTH>
        </SET>
        ]]>
        </VALUE>
    </DATA>
    
    <SELECT id="S1" data="MONTHS">
      <OPTION value="{data.monthno}" label="{data.month}"/>
    </SELECT>
    
    <TEXT label="Month 1 in datasource MONTHS is {MONTHS.data:0.month}" />
    <TEXT label="Month 2 in datasource MONTHS is {MONTHS.data:1.month}" />
</COLUMN>
```
![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/data-example1.xml?title=Data&nbsp;Example1)

### Example #2

This DATA Datasource accesses the nested TEMPLATE root inside of the SELECT's chosen option. The individual rows nested within the selects option are then filtered.

````xml
<GET id="OEE2GET" url="http://someurl.com" autoexecute="true">
        <HEADER/>

        <DATA id="OEE2GET_CATEGORY_SCHEDULED_TIME">
            <FILTER filter="'{OEE_CATEGORY}' == 'Scheduled Time'" />
        </DATA>

        <DATA id="OEE2GET_CATEGORY_AVAILABLE_TIME">
            <FILTER filter="'{OEE_CATEGORY}' == 'Available Time ( as % of 100% )'" />
        </DATA>
        
        <DATA id="OEE2GET_CATEGORY_OPERATING_TIME">
            <FILTER filter="'{OEE_CATEGORY}' == 'Operating Time ( as % of 100% )'" />
        </DATA>
        
        <DATA id="OEE2GET_CATEGORY_EFFECTIVE_TIME">
            <FILTER filter="'{OEE_CATEGORY}' == 'Effective Time ( OEE1 )'" />
        </DATA>
    </GET>
```
Events
Name	Type	Description
clear()		Clears the databroker. Envoked in any [EVENT](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/EVENT) string using <id>.clear()