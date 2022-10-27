![logo](https://fml.dev/assets/images/logo-125x125.png) 
## Overview
The `DATA` datasource widget is nested inside of another datasource and is used to filter, transform and/or access all or part of its parents data. [`DATA`] elements do not use acess data directly but do so by nexting them inside of another data broker and using transforms, aggregation and dot notation to manage data from another source. 

## Usage
The `DATA` datasource widget is used to extract a set or subset of data from its parent datasource and transform that data through the use of the [`TRANSFORM`](./TRANSFORM) widget. Data can also be aggregated based on the `type` attribute.

#### Ideals:
 - to manipulate data.

## Examples
```xml
<DATA id="TEMPLATES" url="data://{DD0.TEMPLATES}" ttl="15m">
	<FILTER filter="{template_type_key} == 8 || {template_type_key} == 29 ||{template_type_key} == 13 &amp;&amp; {template_status} != 1"/>
</DATA>

<SELECT id="DD0" Datasource="ASSETS">
	<OPTION value="{asset_guid}" label="Trailer# {asset_number}"/>
</SELECT>
```
This DATA Datasource accesses the nested TEMPLATE root inside of the SELECT's chosen option. The individual rows nested within the selects option are then filtered.

