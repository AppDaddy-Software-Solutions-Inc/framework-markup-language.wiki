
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
| type            | string | hybrid    | The type of map displayed:  "hybrid", "satellite", "terrain", "roadmap".            |
| zoom            | int    | 5.5     |     The initial zoom level of the map view: 0 - 24.       |
| height          | int    | max     |  The height of the map window. Default sized to fit available space.  |
| width           | int    | max     | The width of the map window. Default sized to fit available space.   |
| showAllPoints   | bool   | true    |  Choose whether or not to adjust zoom level to show all location points on the screen.   |
| style           | string | null     |  Overrides type with a specified style sheet. Use the [style builder](https://mapstyle.withgoogle.com/) to create custom styling.  |
| latitude        | int    | null    |   The starting latitude of the camera.  |
| longitude       | int    | null   |   The starting Longitude of the camera.  |

## Examples

```xml
<?xml version="1.0" encoding="utf-8"?>
<MAP id="MAP-1" version="1.00" >
		<Datasource id ="gps" autoquery="15">
			<url><![CDATA[gps://localhost]]></url>
		</Datasource>
		<Datasource id="boats" autoquery="15"> 
            <url><![CDATA[http://test.6ezq.com/templates/BOATS.xml]]></url>
		</Datasource>
		<Datasource id="planes" autoquery="30">
            <url><![CDATA[http://test.6ezq.com/templates/PLANES.xml]]></url>
		</Datasource>
		
		<ZOOM>{planes.zoom}</ZOOM>
		<MAPTYPE>terrain</MAPTYPE>
		

		<LATITUDE>{planes.latitude}</LATITUDE>
		<LONGITUDE>{planes.longitude}</LONGITUDE>
		
		<LOCATION Datasource="planes" latitude="{latitude}" longitude="{longitude}" marker="{marker}" label="{label}" info="{info}" infoSnippet="{infoSnippet}"/>
		<LOCATION Datasource="boats" latitude="{latitude}" longitude="{longitude}" marker="{marker}" label="{label}" info="{info}" infoSnippet="{infoSnippet}"/>
		<LOCATION Datasource="gps" latitude="{latitude}" longitude="{longitude}" marker="plane.png" label="myWebLocation" info="My Location" infoSnippet="position: {latitude}, {longitude}"/>
</MAP>
```
###### (*fig. a*)
An XML example with the initial camera position set to the users [`GPS`]() location, and two [`LOCATIONS`](./Locations) lists passed to the map to be displayed. Each [`Datasource`]() is then assigned to a [`LOCATIONS`](./Locations) template.  

![Map Example](https://fml.dev/assets/images/docs/MAP-figa.png)
###### (*img. a*)

```xml
<?xml version="1.0"?>

<MAP id="MAP-1">

<Datasource id="INSPECTION" url="/api/inspection/items?key={inspection_key}"/>

<LOCATION marker="dot.png" label="{label}" longitude="{longitude}" latitude="{latitude}" Datasource="INSPECTION">
	<info>
	<![CDATA[<B>question</B>: {value}]]>
	</info>

	<infoSnippet>
	<![CDATA[<B>time</B>: {time} <BR>user:{username}]]>
	</infoSnippet>
</LOCATION>

<ZOOM>15</ZOOM>

<MAPTYPE>satellite</MAPTYPE>

<LATITUDE>{INSPECTION.latitude:3}</LATITUDE>

<LONGITUDE>{INSPECTION.longitude:3}</LONGITUDE>

</MAP>

```
###### (*fig. b*)
An alternate template assigning a single marker to all [`LOCATIONS`](./Locations) in a list, with [`infosnippet`](#infosnippet) and [`info`](#info) being set to specific values from the [`Datasource`]().

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/map-example1.xml?title=Map&nbsp;Example1)

## Other Widgets You May Find Useful:
- [Location](./Location)
- [Datasources](./Datasources)

