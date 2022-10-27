## Overview  <!-- omit in toc -->
The [`DATA`] Datasource is a custom URL that can access the raw xml of any widgets data, including nested structures. This allows for a user to manipulate nested data as if it were its own separate broker.

#### Table of Contents <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Examples](#examples)

## Usage
The [`DATA`] Datasource is used to apply Datasource functionality to raw or nested xml.

#### Ideals:
 - To manipulate a nested piece of data returned from another broker.
 - If a widgets bound element has nested data.

#### Restrictions: 
 - DATA cannot access deeper nests within itself without the use of other methods. 

## Examples
```xml
<Datasource id="TEMPLATES" url="data://{DD0.TEMPLATES}" ttl="15m">
	<FILTER filter="{template_type_key} == 8 || {template_type_key} == 29 ||{template_type_key} == 13 &amp;&amp; {template_status} != 1"/>
</Datasource>

<SELECT id="DD0" Datasource="ASSETS">
	<OPTION value="{asset_guid}" label="Trailer# {asset_number}"/>
</SELECT>
```
This DATA Datasource accesses the nested TEMPLATE root inside of the SELECT's chosen option. The individual rows nested within the selects option are then filtered.

