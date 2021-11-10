
## Overview

The [`LOCATIONS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget) widget is an input widget for [`MAP`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Map-Widget) that contains one or multiple [`MAP`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Map-Widget) markers to be displayed. A [`LOCATIONS`]() list takes a set of individual [`LOCATION`](#location) parameters to display. The [`LOCATIONS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget) data can be passed through a [`DATABROKER`]() or hard coded directly into the [`MAP`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Map-Widget) template. 
<br/> 
<br/>



#### Table Of Contents

- [Location Attributes](#locationattributes)
- [Usage](#Usage)
  - [Ideals](#ideals)
  - [Restrictions](#restrictions)
- [Examples](#examples)
  - [fig. a](#figa)
  - [fig. b](#figb)
  - [fig. c](#figc)



<br/>


## Usage




#### Ideals:
- [`LOCATIONS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget) should be in a separate file to [`MAP`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Map-Widget).
- [`LOCATIONS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget) tied to a [`DATABROKER`]() will update in real time.


#### Restrictions:
- A single [`LOCATION`](#location) must still be contained within [`LOCATIONS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget).
- Both [`latitude`](#latitude) and [`longitude`](#longitude) must be valid to display a [`LOCATION`](#location).
- A [`marker`](#marker) must be a .png file.
- A [`marker`](#marker) image will always be the same size as the original file. 


<br/>
<br/>


## Location Attributes


| Name            | Type   | Default | Description | Req |
|-----------------|--------|---------|-------------|:---:|
| latitude        | Int | null |  The latitude of the coordinate. If the value is null or invalid the marker will not appear. | ✔ |
| longitude       | Int | null | The longitude of the coordinate. If the value is null or invalid the marker will not appear. | ✔ |
| info            | String | null | A text body string of information that appears when clicking a marker. |  |
| infoSnippet     | String  | null | A Header 2 style string of information that appears when clicking a marker. |  |
| label           | String   | null | (Web Only) a Text Label String that overlays the marker icon.|  |
| marker          | String (file) | Pin_Drop.png| A file (icon) name with its extension (.png only). The default file size is rendered as the marker size. |     |
| visible         | Bool  | true | Sets the marker to be visible by the user on the `MAP` screen. This is set to true by default.|     |
| databroker         | string  | null | Sets the databroker to be called for the location template|     |

<br/> 
<br/>


## Examples

<br/>

```xml 
<?xml version="1.0"?>
<LOCATIONS>

  <LOCATION>
    <latitude>34.478900</latitude>
    <longitude>-70.232740</longitude>
	  <info>Boat 1 is shipping Cargo 2</info>
	  <infoSnippet>Boat 1 is Active</infoSnippet>
	  <label>Boat 1</label>
    <marker>boat.png<marker>
  </LOCATION>

        //An individual location in the list.  

  <LOCATION>
    <latitude>36.478900</latitude>
    <longitude>-71.232740</longitude>
	  <info>Boat 2 is shipping Cargo 3</info>
	  <infoSnippet>Boat 2 is Docked</infoSnippet>
	  <label>Boat 2</label>
    <marker>boat.png<marker>
  </LOCATION>
  
</LOCATIONS>
```
###### (*Fig. a*)
BOATS.xml [`LOCATIONS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget) list example.  
<br/>
<br/>



```xml
		<DATABROKER id ="gps" autoquery="15">
			<url><![CDATA[gps://localhost]]></url>
		</DATABROKER>
		<DATABROKER id="boats" autoquery="15"> 
            <url><![CDATA[http://test.6ezq.com/templates/BOATS.xml]]></url>
		</DATABROKER>  
    
          //setting the databroker to a template file.

	<LOCATION databroker="gps" latitude="{latitude}" longitude="{longitude}" marker="plane.png" label="myWebLocation" info="My Location" infoSnippet="position: {latitude}, {longitude}"/>

	<LOCATION databroker="boats" latitude="{latitude}" longitude="{longitude}" marker="{marker}" label="{label}" info="{info}" infoSnippet="{infoSnippet}"/>

        //assigning the databroker to a LOCATION template
```
###### (*Fig. b*)

An example of passing [`LOCATIONS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget) to a [`MAP`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Map-Widget) to be displayed. Setting a [`DATABROKER`]() and assigning it to a [`LOCATION`](#location) template. The [`GPS`]() [`DATABROKER`]() is set to use *plane.png* for all [`marker`]()s, where the "boats" [DATABROKER]() is set to use the [`marker`](#marker) called in the *BOATS.xml* file.  
<br/>
<br/>




```xml
<LOCATION marker="dot.png" label="{label}" longitude="{longitude}" latitude="{latitude}" databroker="INSPECTION">
	<info>
	<![CDATA[<B>question</B>: {value}]]>
	</info>

	<infoSnippet>
	<![CDATA[<B>time</B>: {time} <BR>user:{username}]]>
	</infoSnippet>
</LOCATION>
```
###### (*Fig. c*)

An example of assigning the *time* and *value* to the [`info`](#info) and [`infosnippet`](#infosnippet) of each [`LOCATION`](#location) in a list. 
<br/>
<br/>
<br/>


### Other Widgets You May Find Useful:
- [Map Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Map-Widget)
- [Databroker Widget]()
<br/>
<br/>
<br/>

