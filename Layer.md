## Overview

The [`LAYER`](./Layer) widget defines a map tile layer for the [`MAP`](./Map).
 
#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Location Attributes](#location-attributes)
- [Examples](#examples)
        - [(*Fig. a*)](#fig-a)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage

#### Ideals:
- [`LOCATIONS`](./Locations) should be in a separate file to [`MAP`](./Map).
- [`LOCATIONS`](./Locations) tied to a [`Datasource`]() will update in real time.

#### Restrictions:
- A [`LAYER`](#layer) must still be contained within a [`MAP`](./Map).
- If multiple [`LAYER`](#layer)'s are defined, they are stacked in the same order as defined in the template.

## Layer Attributes

| Name            | Type   | Default | Description | Req |
|-----------------|--------|---------|-------------|:---:|
| url             | string | https://tile.openstreetmap.org/{z}/{x}/{y}.png | The url to the tile provider | |
| visible         | bool   | true    | Shows/hides the layer on the `MAP` | |

## Examples

```xml 
<?xml version="1.0"?>
<MAP>
    <LAYER url="https://tile.openstreetmap.org/{z}/{x}/{y}.png"/>
    <LAYER url="https://api.mapbox.com/v4/mapbox.satellite/{z}/{x}/{y}@2x.jpg90access_token=<mapbox api key>"/>  
</MAP>
```

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/map-example1.xml?title=Map&nbsp;Example1)


## Other Widgets You May Find Useful:
- [`MAP`](./Map)
- [`MARKER`](./Marker)
- [Datasources](./Datasources)