
## Overview

The [`MAP`](./Map) widget displays a Google Map window. The [`MAP`](./Map) widget can be populated by a list of [`LOCATIONS`](./Locations).

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Map Attributes](#map-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
				- [(*fig. b*)](#fig-b)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage

#### Ideals:
- [`MAP`](./Map) should always be passed seperate [`LOCATIONS`](./Locations) files.
- [`MAP`](./Map) can update [`LOCATIONS`](./Locations) in real time via [`Datasource`]().

#### Restrictions:
- [`style`](#style) will always override [`maptype`](#maptype), but a [`maptype`](#maptype) can be set in the [style builder](https://mapstyle.withgoogle.com/).
- [`MAP`](./Map) will reload [`LOCATIONS`](./Locations) when it detects a change. 

## Map Attributes
| Name            | Type   | Default | Description | Req |
|-----------------|--------|---------|-------------|:--------:|
| zoom            | int    | 16      | The initial zoom level of the map view: 1 - 20.       |
| height          | int    | max     | The height of the map window. Default sized to fit available space.  |
| width           | int    | max     | The width of the map window. Default sized to fit available space.   |
| latitude        | int    | null    |   The starting center point latitude of the map |
| longitude       | int    | null    |   The starting center point longitude of the map  |

## Examples

```xml
<MAP id="MAP-1" zoom="5" latitude="34.478900" longitude="-70.232740">	
    
        <LAYER url="https://tile.openstreetmap.org/{z}/{x}/{y}.png"/>
	<LAYER url="https://api.mapbox.com/v4/mapbox.satellite/{z}/{x}/{y}@2x.jpg90?access_token=pk.eyJ1IjoiYXBwZGFkZHkiLCJhIjoiY2xibzR0aDNmMHh4cTNxbGI2N2o4a2k4MyJ9.riZsjgk7CLABuqelqyV6fg"/>

	<GPS id="gps" autoquery="15"/>	
	<GET id="boats" autoquery="15"> 
		<url><![CDATA[https://fml.dev/assets/templates/examples/data/boats.xml]]></url>
	</GET>	
	<GET id="planes" autoquery="30">
		<url><![CDATA[https://fml.dev/assets/templates/examples/data/planes.xml]]></url>
	</GET>

	<MARKER data="planes" latitude="{data.latitude}" longitude="{data.longitude}">
		<TOOLTIP label="({data.latitude},{data.longitude})">
			<ICON icon="airplanemode_active" color="{data.color}" rotation="{data.heading}"/>
		</TOOLTIP>
	</MARKER>
		
	<MARKER data="boats" width="35" height="35" latitude="{data.latitude}" longitude="{data.longitude}">
		<TOOLTIP label="({data.latitude},{data.longitude})">
			<ICON icon="directions_boat_rounded" color="blue" rotation="{data.heading}"/>
		</TOOLTIP>
		<TEXT value="hello"/>
	</MARKER>
	
	<MARKER data="gps" latitude="{data.latitude}" longitude="{data.longitude}">
		<ICON icon="gps_fixed" color="yellow"/>
	</MARKER>	
</MAP>
```
###### (*fig. a*)
An XML example with the initial camera position set to the users [`GPS`]() location, and two data driven [`MARKER`](./Marker) points.

![Map Example](https://fml.dev/assets/images/docs/MAP-figa.png)
###### (*img. a*)

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/map-example1.xml?title=Map&nbsp;Example1)

## Other Widgets You May Find Useful:
- [Location](./Location)
- [Datasources](./Datasources)

