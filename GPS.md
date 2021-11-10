## Overview  <!-- omit in toc -->
The [`GPS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/GPS) databroker is a custom URL that returns the gps data on the device. It can be accessed by using the url="gps:\\\\LocalHost?" in the [DATABROKER] widget.


#### Table Of Contents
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
The [`GPS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/GPS) is used to access device location data from within a template.

#### Ideals:
 - To access device location data.

#### Restrictions: 
 - Only works on mobile platforms with a GPS.


## Properties
| Name    | Type    | Description |
|---------|---------|:------------:|
| latitude | String | The latitude of the device. |
| longitude| String | The longitude of the device. |
| altitude | String | The altitude of the device. |
| speed  (future)  | String | The speed of the device. |
| heading (future)    | String | The heading of the device. |


## Examples

```xml
<TEMPLATE mandatory="false" id="GPS" version="2" type="1" title="GPS FORM">
	<DATABROKER id="GPS" url="gps://localhost"/>

<CARD width="100%">
<CONTAINER height="80"/>


		<TEXT label="Location Result: {GPS.latitude} {GPS.longitude} {GPS.altitude} {GPS.heading} {GPS.speed}" color="black" size="11"/>
		<BUTTON label="Fire GPS" onclick="fire('GPS')" color="grey"/>

	</CARD>
		
</TEMPLATE>
```
An example showing how to access the GPS data and its bindables.

### Other Widgets You May Find Useful
- [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker)
- [`CALC`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Calc)
- [`PIVOT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Pivot)
- [`SORT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Sort)