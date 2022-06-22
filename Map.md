
## Overview

The [`MAP`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Map-Widget) widget is a [`Framework Widget`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Framework-Widgets) that displays a Google Map window. The [`MAP`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Map-Widget) widget can be populated by a list of [`LOCATIONS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget).

<br/>



#### Table Of Contents

- [Map Attributes](#mapattributes)
- [Usage](#Usage)
  - [Ideals](#ideals)
  - [Restrictions](#restrictions)
- [Examples](#examples) 
  - [fig. a](#figa) 
  - [img. a](#imga) 
  - [fig. b](#figb)

<br/>


## Usage




#### Ideals:
- [`MAP`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Map-Widget) should always be passed seperate [`LOCATIONS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget) files.
- [`MAP`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Map-Widget) can update [`LOCATIONS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget) in real time via [`DATABROKER`]().

#### Restrictions:
- [`style`](#style) will always override [`maptype`](#maptype), but a [`maptype`](#maptype) can be set in the [style builder](https://mapstyle.withgoogle.com/).
- [`MAP`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Map-Widget) will reload [`LOCATIONS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget) when it detects a change. 


<br/>
<br/>


## Map Attributes
| Name            | Type   | Default | Description | Req |
|-----------------|--------|---------|-------------|:--------:|
| type            | String | hybrid    | The type of map displayed:  "hybrid", "satellite", "terrain", "roadmap".            |
| zoom            | Int    | 5.5     |     The initial zoom level of the map view: 0 - 24.       |
| height          | Int    | max     |  The height of the map window. Default sized to fit available space.  |
| width           | Int    | max     | The width of the map window. Default sized to fit available space.   |
| showAllPoints   | Bool   | true    |  Choose whether or not to adjust zoom level to show all location points on the screen.   |
| style           | String | null     |  Overrides type with a specified style sheet. Use the [style builder](https://mapstyle.withgoogle.com/) to create custom styling.  |
| latitude        | Int    | null    |   The starting latitude of the camera.  |
| longitude       | Int    | null   |   The starting Longitude of the camera.  |

<br/>
<br/>


## Examples
<br/>

```xml
<?xml version="1.0" encoding="utf-8"?>
<MAP id="MAP-1" version="1.00" >
		<DATABROKER id ="gps" autoquery="15">
			<url><![CDATA[gps://localhost]]></url>
		</DATABROKER>
		<DATABROKER id="boats" autoquery="15"> 
            <url><![CDATA[http://test.6ezq.com/templates/BOATS.xml]]></url>
		</DATABROKER>
		<DATABROKER id="planes" autoquery="30">
            <url><![CDATA[http://test.6ezq.com/templates/PLANES.xml]]></url>
		</DATABROKER>
		
		<ZOOM>{planes.zoom}</ZOOM>
		<MAPTYPE>terrain</MAPTYPE>
		

		<LATITUDE>{planes.latitude}</LATITUDE>
		<LONGITUDE>{planes.longitude}</LONGITUDE>
		
		<LOCATION databroker="planes" latitude="{latitude}" longitude="{longitude}" marker="{marker}" label="{label}" info="{info}" infoSnippet="{infoSnippet}"/>
		<LOCATION databroker="boats" latitude="{latitude}" longitude="{longitude}" marker="{marker}" label="{label}" info="{info}" infoSnippet="{infoSnippet}"/>
		<LOCATION databroker="gps" latitude="{latitude}" longitude="{longitude}" marker="plane.png" label="myWebLocation" info="My Location" infoSnippet="position: {latitude}, {longitude}"/>
</MAP>
```
###### (*fig. a*)
An XML example with the initial camera position set to the users [`GPS`]() location, and two [`LOCATIONS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget) lists passed to the map to be displayed. Each [`DATABROKER`]() is then assigned to a [`LOCATIONS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget) template.  

<br/>
<br/>

![Map Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/MAP-figa.png)
###### (*img. a*)


```xml
<?xml version="1.0"?>

<MAP id="MAP-1">

<DATABROKER id="INSPECTION" url="/api/inspection/items?key={inspection_key}"/>


<LOCATION marker="dot.png" label="{label}" longitude="{longitude}" latitude="{latitude}" databroker="INSPECTION">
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
An alternate template assigning a single marker to all [`LOCATIONS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget) in a list, with [`infosnippet`](#infosnippet) and [`info`](#info) being set to specific values from the [`DATABROKER`]().
<br/>
<br/>
<br/>



### Other Widgets You May Find Useful:
- [Locations Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget)
- [Databroker Widget]()
- [Framework Widgets](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Framework-Wrapped-Widgets)
<br/>
<br/>
<br/>