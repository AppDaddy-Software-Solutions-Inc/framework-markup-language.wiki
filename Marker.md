
## Overview

The [`LOCATIONS`](./Locations) widget is an input widget for [`MAP`](./Map) that contains one or multiple [`MAP`](./Map) markers to be displayed. A [`LOCATIONS`]() list takes a set of individual [`LOCATION`](#location) parameters to display. The [`LOCATIONS`](./Locations) data can be passed through a [`Datasource`]() or hard coded directly into the [`MAP`](./Map) template. 
 

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Location Attributes](#location-attributes)
- [Examples](#examples)
        - [(*Fig. a*)](#fig-a)
        - [(*Fig. b*)](#fig-b)
        - [(*Fig. c*)](#fig-c)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage

#### Ideals:
- [`LOCATIONS`](./Locations) should be in a separate file to [`MAP`](./Map).
- [`LOCATIONS`](./Locations) tied to a [`Datasource`]() will update in real time.

#### Restrictions:
- A single [`MARKER`](#marker) must still be contained within [`MAP`](./Map).
- Both [`latitude`](#latitude) and [`longitude`](#longitude) must be valid to display a [`MARKER`](#marker).
- The body of the [`MARKER`](#marker) must be made up of valid FML Widgets.

## Location Attributes

| Name            | Type   | Default | Description | Req |
|-----------------|--------|---------|-------------|:---:|
| width           | int     | 20   | The width of the marker area   | |
| latitude        | int     | 20   | The height of the marker area   | |
| latitude        | int     | null   | The latitude of the coordinate. If the value is null or invalid the marker will not appear.   | ✔ |
| longitude       | int     | null   | The longitude of the coordinate. If the value is null or invalid the marker will not appear.  | ✔ |
| visible         | bool    | true   | Sets the marker to be visible by the user on the `MAP` screen. This is set to true by default.|     |
| data            | string  | null   | Sets the Datasource to be called for the location template|     |

## Examples

```xml 
<?xml version="1.0"?>
<MAP>
	<MARKER data="planes" latitude="{data.latitude}" longitude="{data.longitude}">
		<TOOLTIP label="({data.latitude},{data.longitude})">
			<ICON icon="airplanemode_active" color="{data.color}" rotation="{data.heading}"/>
		</TOOLTIP>
	</MARKER>
  
</MAP>
```

## Other Widgets You May Find Useful:
- [`MAP`](./Map)
- [Datasources](./Datasources)

