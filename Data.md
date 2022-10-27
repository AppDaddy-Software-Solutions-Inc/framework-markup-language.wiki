![logo](https://fml.dev/assets/images/logo-125x125.png) 
## Overview
The `DATA` datasource widget can be used standalone to store static data. I can also be linked to another datasource element directly by specifying the source datasource by is `id` in its `data` attribute or indirectly by nested it inside of another datasource. When its parent's data (if specified) changes, that data is fed to the `DATA` datasource automatricallyt and transformed and aggregated accordingly.

## Usage
The `DATA` datasource widget is used to extract a set or subset of data from its parent datasource and transform that data through the use of the [`TRANSFORM`](./TRANSFORM) widget. Data can also be aggregated based on the `type` attribute.

#### Ideals:
 - to manipulate data.

## Examples

example #1

The following snioppet demonstrates a static `DATA` element used to store information for use in the [`SELECT`](./SELECT) element.

```xml
<DATA id="MONTHS" root="DATA">
    <VALUE>
    <![CDATA[
    <SET>
        <DATA>
            <monthno>1</monthno>    
            <month>January</month>    
        </DATA>
        <DATA>
            <monthno>2</monthno>    
            <month>February</month>
        </DATA>
        <DATA>
            <monthno>3</monthno>    
            <month>March</month>
        </DATA>
        <DATA>
            <monthno>4</monthno>    
            <month>April</month>
        </DATA>
        <DATA>
            <monthno>5</monthno>    
            <month>May</month>
        </DATA>
        <DATA>
            <monthno>6</monthno>    
            <month>June</month>
        </DATA>
        <DATA>
            <monthno>7</monthno>    
            <month>July</month>
        </DATA>
        <DATA>
            <monthno>8</monthno>    
            <month>August</month>
        </DATA>
        <DATA>
            <monthno>9</monthno>    
            <month>September</month>
        </DATA>
        <DATA>
            <monthno>10</monthno>    
            <month>October</month>
        </DATA>
        <DATA>
            <monthno>11</monthno>    
            <month>November</month>
        </DATA>
        <DATA>
            <monthno>12</monthno>    
            <month>December</month>
        </DATA>
    </SET>
    ]]>
    </VALUE>
</DATA>

<SELECT id="S1" datasource="MONTHS">
  <OPTION value="{DATA.monthno}" label="{DATA.month}"/>
</SELECT>
```

This DATA Datasource accesses the nested TEMPLATE root inside of the SELECT's chosen option. The individual rows nested within the selects option are then filtered.

