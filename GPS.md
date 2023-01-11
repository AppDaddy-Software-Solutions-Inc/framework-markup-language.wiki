## Overview  <!-- omit in toc -->
The [`GPS`](./GPS) Datasource returns the location services data on the device that can be bound to.

#### Table of Contents <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Properties](#properties)
- [Examples](#examples)
	- [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`GPS`](./GPS) is used to access device location data from within a template.

#### Ideals:
 - To access device location data on web or mobile.

#### Restrictions: 
 - Only works on mobile platforms with location services enabled.
 - Accuracy of the reading depends on the device and users settings.
 - Availability of properties depends on the device and user settings.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id          | string     | null   | The id of the widget used for databinding. |
| enabled | bool | true | If the datasource is enabled. | |
| onsuccess       | string/Event   | null  |  The string of events the broker will execute upon a successful query.  |
| onfail          | string/Event   | null  |  The string of events the broker will execute upon a failed query.  |
| autoexecute         | bool   | true      |  If the widget will fire when the template is first opened or on url change |
| latitude | double| The latitude of the device. |
| longitude| double | The longitude of the device. |
| accuracy | double | The lat/long accuracy of the reading. |
| altitude | double | The altitude of the device. |
| speed  | double| The speed of the device. |
| speedaccuracy | double| The speed accuracy of the reading. |
| heading    | double| The heading of the device. |
| epoch    | int | The epoch of the reading. |
| user    | string | User who was signed in during the gps ping |
| username    | string | User's username who was signed in during the gps ping |

## Attributes (Data Specific)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| **data**        | List of `item` where `item` is a Map<String, String> or another List of `item` |   | If the response is encoded as valid json or xml it is deserialized and addressable using [`DOTNOTATION`](./Databinding)   |
| queueType       | string   | replace   | `replace`, `lifo`, `fifo`, `append`, `prepend`. Defines the data aggregation strategy for data returned from initial and subsequent calls. `replace` (default) replaces all data after each subsequent call. `lifo` (last in first out), `fifo` (first in first out), `append` and `prepend` are all used in conjunction with the `maxrecords` attribute |
| maxrecords      | int    | 10000   | The maximum size `data` can grow to. This works in concert with `type` |
| root            | string   | |   The root tag that defines the repeatable items in `data`. This can be a nested field. If not specified, the list is segmented by the first repeatable element found in the data set  |
| ttl             | int(s,m,h)   | 0s       |   `Time to Live` caches data in the local persistent `HIVE` database for the period specified. This saves requerying data that changes infrequently  |
| rowcount        | int    | 0       | The number of records in `data` |
|||||
| latitude | double | | The latitude of the device. |
| longitude| double | |The longitude of the device. |
| accuracy | double | | The lat/long accuracy of the reading. |
| altitude | double | | The altitude of the device. |
| speed    | double | | The speed of the device. |
| speedaccuracy | double | | The speed accuracy of the reading. |
| heading  | double | | The heading of the device. |
| epoch    | int    | | The epoch of the reading. |
| user     | string | | User who was signed in during the gps ping |
| username | string | | User's username who was signed in during the gps ping |

## Methods (Data Specific)
| Name            | Type   | Description |
|-----------------|--------|-------------|
| clear() || Clears `data`. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.clear() | |
| add(jsonOrXml, index) | string, int | Deserializes the jsonOrXml string and adds it to the end of `data` or at position `index` if specified. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.add(jsonOrXml, index) | |
| remove(index) | int | Removes the last item from `data` or from position `index` if specified. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.remove(index) | |
| reverse() |  | Reverses `data`. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.reverse() | |

## Events
| Name            | Type   | Description |
|-----------------|--------|-------------|
| start() || Starts the gps. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.start() | |
| stop() || Stops the gps. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.stop() | |
| clear() || Clears the location data. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.clear() | |

## Examples

```xml
<FML title="MAP (example1)" linkable="true">

	<INCLUDE url="assets/templates/examples/header.xml"/>
	<INCLUDE url="assets/templates/examples/footer.xml"/>

	<GPS id="gps" />

	<MAP id="MAP-1" zoom="5" latitude="{gps.data.latitude}" longitude="{gps.data.longitude}">

		<LAYER url="https://tile.openstreetmap.org/{z}/{x}/{y}.png" />
		<LAYER url="https://api.mapbox.com/v4/mapbox.satellite/{z}/{x}/{y}@2x.jpg90?access_token=pk.eyJ1IjoiYXBwZGFkZHkiLCJhIjoiY2xibzR0aDNmMHh4cTNxbGI2N2o4a2k4MyJ9.riZsjgk7CLABuqelqyV6fg" />

		<MARKER data="gps" latitude="{data.latitude}" longitude="{data.longitude}">
			<ICON icon="gps_fixed" color="yellow"/>
		</MARKER>
	</MAP>
    
    <BOX expand="false" color="blur" width="100%">
        <PAD all="10">
            <TEXT value="gps.data - **lat: {gps.data.latitude} long: {gps.data.longitude}**" color="white"/>
        </PAD>
    </BOX>

</FML>
```

An example showing how to access the GPS data and its bindables.

### Other Widgets You May Find Useful
- [`MAP`](./Map)
- [`GET`](./Get)
- [`TEXT`](./Text)