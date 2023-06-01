## Overview  <!-- omit in toc -->
The [`DISTINCT`](./Distinct) is a child of [Datasources](./Datasources) that returns only rows that contain a unique/distinct field value.

#### Table of Contents <!-- omit in toc -->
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
The [`DISTINCT`](./Distinct) is useful for removing data from a [Datasource](./Datasources) that is not unique based on its source field.

#### Ideals:
 - `DISTINCT` should be used only if you need to remove repeat value occurrences of a specific source.

#### Restrictions: 
> DISTINCT is case sensitive. You can chain other transforms and manipulate the data further to remove this.

#### Parent: 
[Datasources](./Datasources)

#### Children:
None

## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| field | string | "" | the field name to check distinct values against | ✔ |
| enabled | bool | "true" | boolean expression to (en/dis)able the datasource | ✔ |

## Examples

###### (*fig. a*)
[DISTINCT on a DATA datasource](#Examples)
```xml
<FML>  
	<!-- We used a DATA datasource but any datasource can be used -->
	<DATA id="distinctArrivals">
		<DISTINCT field="arrivalDayOfWeek"/>
	</DATA>
</FML>
```

### Other Widgets You May Find Useful
- [Datasources](./Datasources)
- [`CALC`](./Calc)
- [`PIVOT`](./Pivot)
- [`SORT`](./Sort)