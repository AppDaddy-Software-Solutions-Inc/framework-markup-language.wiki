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
        - [(*QR Code Reader*)](#qr-code-reader)
  - [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`CAMERA`](./Camera) is used to get image data from a user's device, it outputs utf8 encoded base64 .jpg files.

#### Ideals:
- To allow the user to take a single or multiple images.
- To read and capture `ocr`, `barcode`, `face` or other [`DETECTOR`] data.

#### Restrictions: 
- The widget must be in a visible area on the stack. If Fullscreen is desired, it must be a direct child of [`TEMPLATE`](./Template) at the top position of the [`STACK`](./Stack)
- Like [`FILE`](./file), [`CAMERA`](./Camera) should not do an eval or event on its value, only straight bindings as parsing the base64 string is not efficient.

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
	<!--CAMERA-->
	<COL halign="center">

		<BUTTON onclick="c1.set(true,'visible');c1.stop();">
			<BOX expand="false" border="all" bordercolor="=!noe({c1.data.file}) ? green : 'red'" pad="20">
				<ICON icon="camera" visible="=noe({c1.data.file})"/>
				<IMAGE url="{c1.data.file}" visible="=!noe({c1.data.file})"/>
			</BOX>
		</BUTTON>

		<TEXT value="Image captured, tap to retake" color="grey" visible="=!noe({c1.data.file})"/>
	</COL>
	<INPUT id="F20060" visible="false" post="true" value="={c1.data.file}"/>
        <!--CAMERA MUST be in the outer most level of the stack to appear full screen-->
	<CAMERA id="c1" visible="false" onsuccess="c1.set(false, 'visible');c1.stop();" onfail="toast('Camera error, please retry')" enabled="{c1.visible}">
		<POS right="0">
			<BUTTON onclick="c1.set(false, 'visible');c1.stop();">
				<ICON icon="close" color="white"/>
			</BUTTON>
		</POS>
	</CAMERA>

</FML>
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
        </STACK>
    </MODAL>
</FML>
```
###### (*QR Code Reader*)
![QR Code Reader in Modal](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/qrcamera.png)


### Other Widgets You May Find Useful
- [Datasources](./Datasources)
- [BUTTON](./Button)  
- [BARCODE](./Barcode)
- [BIOMETRIC](./Biometric)
- [OCR](./OCR)
