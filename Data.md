## Overview  <!-- omit in toc -->
The [`DATA`] databroker is a custom URL that can access the raw xml of any widgets data, including nested structures. This allows for a user to manipulate nested data as if it were its own separate broker.

#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
		- [Parent:](#parent)
		- [Children:](#children)
- [Widget Attributes](#widget-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*fig. b*)](#fig-b)
	- [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`DATA`] databroker is used to apply databroker functionality to raw or nested xml.

#### Ideals:
 - To manipulate a nested piece of data returned from another broker.
 - If a widgets bound element has nested data.

#### Restrictions: 
 - DATA cannot access deeper nests within itself without the use of other methods. 




## Examples
```xml
<DATABROKER id="TEMPLATES" url="data://{DD0.TEMPLATES}" ttl="15m">
	<FILTER filter="{template_type_key} == 8 || {template_type_key} == 29 ||{template_type_key} == 13 &amp;&amp; {template_status} != 1"/>
</DATABROKER>

<SELECT id="DD0" databroker="ASSETS">
	<OPTION value="{asset_guid}" label="Trailer# {asset_number}"/>
</SELECT>
```
This DATA DATABROKER accesses the nested TEMPLATE root inside of the SELECT's chosen option. The individual rows nested within the selects option are then filtered.


