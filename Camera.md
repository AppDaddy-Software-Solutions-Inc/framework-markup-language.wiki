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
        - [(*QR Reader Template*)](#qr-reader-template)
        - [(*QR COde Reader*)](#qr-code-reader)
  - [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`CAMERA`](./Camera) is used to get image data from a user's device, it outputs utf8 encoded base64 .jpg files.

#### Ideals:
- 1
- 2

#### Restrictions: 
- 1
- 2

#### Parent: 
Any

## Widget (`CAMERA`) Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| id | string | n/a | Datasource id to allow binding | ✔ |
| controls | bool | true | Adds a shutter button |  |
| onsuccess | string | n/a | [Event](./Event) string to execute on success | |
| onfail | string | n/a | [Event](./Event) string to execute on fail | |
| oninitialized | string | n/a | [Event](./Event) string to execute on initialization | |

> Camera also contains the base [Datasource](./Datasources) attributes as well as the viewable widget attributes like width, height, visible etc.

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

###### (*QR Reader Template*)
```xml
<FML>
    <COL center="true" height="100%">
        <BUTTON label="Open QR Reader" onclick="qrcamwindow.open()" type="outlined" />
        <PAD all="20">
    </COL>
    <MODAL id="qrcamwindow" width="300" height="400">
        <STACK>
            <CAMERA id="qrcam" controls="false" invert="true" cropx="20" cropy="70" cropwidth="260" cropheight="260" enabled="true" width="300" height="400">
                <DETECTOR id="QRCODE" type="barcode" />
            </CAMERA>
            <POS left="20" top="70">
                <BOX height="260" width="260" border="all" borderwidth="2" bordercolor="black" radius="4" />
            </POS>
            <POS left="20" top="70">
                <BOX height="260" width="260" border="all" borderwidth="1" bordercolor="yellow" radius="4" />
            </POS>
            <POS left="2" top="2">
                <LINK onclick="qrcam.set(!{qrcam.invert}, invert)"><ICON icon="flip_camera_ios_outlined"/></LINK>
            </POS>
        </STACK>
    </MODAL>
</FML>
```
###### (*QR COde Reader*)
![QR Code Reader in Modal](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/qrcamera.png)


### Other Widgets You May Find Useful
- [Datasources](./Datasources)
- [BUTTON](./Button)  
- [BARCODE](./Barcode)
- [BIOMETRIC](./Biometric)
- [OCR](./OCR)
