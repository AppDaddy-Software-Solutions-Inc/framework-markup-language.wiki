## Overview  <!-- omit in toc -->
The [`CAMERA`](./Camera) is a [Datasource](./Datasources), as well as a interactable graphical widget. When a device has a camera this widget will give access to the hardware and any subsequent data from it (pictures/stream).
#### Table of Contents <!-- omit in toc -->
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
    - [Parent:](#parent)
- [Widget (`CAMERA`) Attributes](#widget-camera-attributes)
- [Examples](#examples)
        - [(*Camera Template*)](#camera-template)
        - [(*Camera*)](#camera)
  - [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`CAMERA`](./Camera) is used to get picture data, it outputs utf8 encoded base64 jpg files 

#### Ideals:
 - `CAMERA` should be used for laying out 7+ items on a trivial screen size, otherwise consider one or both of a Row/Column
 - `ITEM` children should be similarly sized to ensure visual consistency

#### Restrictions: 
> The `height` or `width` attribute on `ITEM` is required for the cross-directional axis

> The `CAMERA` `ITEM`s must be smaller than the minimum screen size

> The direction indicates its forced extent and the cross-axis is its fit extent, so a horizontal direction `CAMERA` will try and fit items vertically and then force another column of items when there is no more room.

#### Parent: 
Any

## Widget (`CAMERA`) Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| data | URL | n/a | Data source | |
| scrollshadows | bool | false | Shadows to indicate scrollable | |
| direction | string | "Vertical" | Direction of camera list | |

> Camera also contains the base [Datasource](./Datasources) attributes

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
