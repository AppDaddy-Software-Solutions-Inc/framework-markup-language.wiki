## Overview  <!-- omit in toc -->
The [`SUBQUERY`](./Subquery) is a child of [Datasources](./Datasources) that takes a Datasource as a child, and preforms that data query on each row inserting the record into the target.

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
The [`SUBQUERY`](./Subquery) is useful for combining data that requires subqueries when backend access or design is unavailable.

#### Ideals:
 - `SUBQUERY` should be used only if you need to preform an addition on every row returned.

#### Restrictions: 
> SUBQUERY, like all data transforms, is very hardware intensive and therefore must be used sparingly. If the ability to preform an operation on the backend is available, that should be the first option.
> SUBQUERY, will add the speed for each call to the time to return for the parent datasource, and therefore will make it slower by a multiple of each row vs time to complete of the child queries.

#### Parent: 
[Datasources](./Datasources)

#### Children:
[Datasources](./Datasources)


## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| target | string | "" | the target name to assign the returned value to | ✔ |
| enabled | bool | "true" | boolean expression to (en/dis)able the datasource | ✔ |

## Examples

###### (*fig. a*)
[SUBQUERY on a GET datasource, with a GET child](#Examples)
```xml
	<GET id="trackerdata" autoexecute="false" url="resources/planedata.json">

		<SUBQUERY target="jeff">
			<GET id="departureLocationData" autoexecute="false" url="https://aircharterguide-api.tuvoli.com/api/v1/airport/details?airportCode={estDepartureAirport}">
				<HEADER key="Content-Type" value="application/json; charset=utf-8"/>
			</GET>
		</SUBQUERY>

	</GET>
        <TEXT value="data 1: {trackerdata.data:0.jeff.AirportName}" color="black"/>
</FML>
```

### Other Widgets You May Find Useful
- [Datasources](./Datasources)
- [`CALC`](./Calc)
- [`PIVOT`](./Pivot)
- [`SORT`](./Sort)