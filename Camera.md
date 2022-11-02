## Overview  <!-- omit in toc -->
The [`GRID`](./Grid) is an adaptive layout widget that lists many widgets in both directions regardless of screen size. It is a very consistent widget at the cost of some control over `ROW`/`COLUMN`.  

#### Table of Contents <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
		- [Parent:](#parent)
		- [Children:](#children)
- [Widget (`GRID`) Attributes](#widget-grid-attributes)
- [Widget (`ITEM`) Attributes](#widget-item-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*fig. b*)](#fig-b)
				- [(*img. a*)](#img-a)
				- [(*img. b*)](#img-b)
				- [(*img. c*)](#img-c)
	- [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`GRID`](./Grid) is the best layout widget to display a lot of widgets in varying/changing screen sizes. It can take in a Datasource and replicate the child `ITEM` for each data row the broker returns.

#### Ideals:
 - `GRID` should be used for laying out 7+ items on a trivial screen size, otherwise consider one or both of a Row/Column
 - `ITEM` children should be similarly sized to ensure visual consistency

#### Restrictions: 
> The `height` or `width` attribute on `ITEM` is required for the cross-directional axis

> The `GRID` `ITEM`s must be smaller than the minimum screen size

> The direction indicates its forced extent and the cross-axis is its fit extent, so a horizontal direction `GRID` will try and fit items vertically and then force another column of items when there is no more room.

#### Parent: 
Any

#### Children:
[`ITEM`](#Widget-(`ITEM`)-Attributes)

## Widget (`GRID`) Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| data | URL | n/a | Data source | |
| scrollshadows | bool | false | Shadows to indicate scrollable | |
| direction | string | "Vertical" | Direction of grid list | |

## Widget (`ITEM`) Attributes

The `ITEM` is a wrapper for children of grid. When driven from a [Datasources](./Datasources) you can use a single `ITEM` child to be replicated for each return row of data, otherwise each `ITEM` child will be built out individually. `ITEM` has a built in [`BOX`](./Box) with 4px padding all around with a `COLUMN` for its children. 

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| height | int | n/a | Height of each `ITEM`, see [restriction](#Restrictions) |✔|
| width | int | n/a | Width of each `ITEM`, see [restriction](#Restrictions) |✔|

## Examples

###### (*Camera Template*)

```xml
<FML>
	<VAR id="istaking" value="true"/>
    <COL center="true" height="100%">
        <BUTTON label="Open Camera" onclick="camwindow.open()" type="outlined" />
        <PAD all="20">
            <TEXT visible="=!noe({camera.data.name})">
                name: {camera.data.name}, type: {camera.data.type}, ext: {camera.data.extension}, size: {camera.data.size} 
            </TEXT>
        </PAD>
        <SCROLLER height="400">
            <TEXT size="8">
                <!-- ```{camera.data.file}``` -->
            </TEXT>
        </SCROLLER>
    </COL>
    <MODAL id="camwindow">
        <CENTER visible="true">
            <STACK>
                <BOX width="100%" height="100%" color="black"/>
                <CAMERA controls="false" enabled="true" id="camera" width="100%" height="100%" oninitialized="istaking.set(false)" onsuccess="post.start();" onfail="set('returnerror', 'We were unable to access your camera, please enter your details or try again.');back();">
                    <CENTER>
                        <BUSY id="busy" visible="false" width="100%" height="100%"/>
                    </CENTER>
                </CAMERA>
                <COL halign="center">
                    <BUTTON type="elevated" color="white" enabled="=!{istaking}" onclick="set('istaking', 'true');set('busy.visible', 'true');wait('50ms');camera.snapshot();camera.stop();wait('500ms');set('busy.visible', 'false');camwindow.close();">
                        <ICON icon="photo_camera_outlined" /> <TEXT bold="true" color="#333333" label="Take Photo"></TEXT>
                    </BUTTON>
                </COL>
            </STACK>
        </CENTER>
    </MODAL>
</FML>
```

###### (*Camera*)
![Camera in Modal](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/camera.png)


### Other Widgets You May Find Useful
- [Datasources](./Datasources)
- [`BUTTON`](./Button)  
