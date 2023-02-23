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

#### Restrictions:
- A [`LAYER`](#layer) must still be contained within the [`MAP`](./Map) element.
- If the map [`LAYER`](#layer) is not specified, the [`MAP`](./Map) will user the [open street map](https://www.openstreetmap.org/copyright).
- If multiple [`LAYER`](#layer)'s are defined, they are stacked in the same order as defined in the template.

## Layer Attributes

| Name            | Type   | Default | Description | Req |
|-----------------|--------|---------|-------------|:---:|
| url             | string | https://tile.openstreetmap.org/{z}/{x}/{y}.png | The url to the tile provider | ✔ |
| visible         | bool   | true    | Shows/hides the layer on the `MAP` | |

## Examples

```xml 
<?xml version="1.0"?>
<MAP>
    <LAYER url="https://tile.openstreetmap.org/{z}/{x}/{y}.png"/>
    <LAYER url="https://api.mapbox.com/v4/mapbox.satellite/{z}/{x}/{y}@2x.jpg90access_token=<mapbox api key>"/>  
</MAP>
```

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/map-example1.xml&amp;title=Map&nbsp;Example1)


## Other Widgets You May Find Useful:
- [`MAP`](./Map)
- [`MARKER`](./Marker)
- [Datasources](./Datasources)