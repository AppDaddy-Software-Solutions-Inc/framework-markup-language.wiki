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

<html>
<body>
<!--StartFragment--><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--color-border-muted); color: rgb(36, 41, 47); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Events</h2>

Name | Type | Description
-- | -- | --
start() |   | Fires the databroker. Envoked in any EVENT string using <id>.start()
stop() |   | Stops the databroker. Envoked in any EVENT string using <id>.stop()
clear() |   | Clears the databroker. Envoked in any EVENT string using <id>.clear()

<!--EndFragment-->
</body>
</html>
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