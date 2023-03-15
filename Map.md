
## Overview

The [`MAP`](./Map) widget displays a Map window based off of ['leaflet.js'](https://leafletjs.com/). The [`MAP`](./Map) widget can display [`MARKER`](./Marker)'s as well as one or more map [`LAYER`](./Layer)'s.

#### Table of Contents <!-- omit in toc -->
- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes :: VisibleWidget (inherited attributes)](#attributes--visiblewidget-inherited-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)


## Usage

#### Ideals:
- [`MAP`](./Map) requires at least one [`LAYER`](./Layer) in order to display. The example below shows a layer from openstreets whichis an open source map tile provider as well as a satellite layer from mapbox which requires an API subscription.
- [`MAP`](./Map) can update [`MARKER`](./Marker)'s in real time via [`Datasource`]().

#### Restrictions:
- [`MAP`](./Map) will reload [`MARKER`](./Marker)'s when data droven markers change. 

## Attributes :: [VisibleWidget](./VisibleWidget) (inherited attributes)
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
	<LAYER url="https://api.mapbox.com/v4/mapbox.satellite/{z}/{x}/{y}@2x.jpg90?access_token=<your mapbox api token here>"/>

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

![Map Example](https://fml.dev/images/docs/MAP-figa.png)
###### (*img. a*)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/map-example1.xml)

## Other Widgets You May Find Useful:
- [`MARKER`](./Marker)
- [`LAYER`](./Layer)
- [Datasources](./Datasources)

