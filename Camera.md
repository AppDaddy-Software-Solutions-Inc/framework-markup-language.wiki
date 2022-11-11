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
- To read and capture `ocr`, `barcode`, `face` or other [`DETECTOR`](./Detector) data.

#### Restrictions: 
- The widget must be in a visible area on the stack. If Fullscreen is desired, it must be a direct child of [`TEMPLATE`](./Template) at the top position of the [`STACK`](./Stack)
- Like [`FILE`](./file), [`CAMERA`](./Camera) should not do an eval or event on its value, only straight bindings as parsing the base64 string is not efficient.

#### Parent: 
Any

## Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| id | string | n/a | Datasource id to allow binding | ✔ |
| controls | bool | true | Adds a shutter button |  |
| onsuccess | string | n/a | [Event](./Event) string to execute on success | |
| onfail | string | n/a | [Event](./Event) string to execute on fail | |
| oninitialized | string | n/a | [Event](./Event) string to execute on initialization | |

## Data Bindables
| Name            | Type   | Description |
|-----------------|--------|-------------|
| file || The base64 string representing the file. | |
| name || The name of the image file specified by the device. | |
| type || The mimeType of the file. | |
| size || The size of the file. | |
| extension || The extension type of the file. | |



## Events
| Name            | Type   | Description |
|-----------------|--------|-------------|
| start() || Starts the camera. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.start() | |
| stop() || Stops the camera. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.stop() | |
| clear() || Clears the cameras image data. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.clear() | |
| snapshot() || Takes a snapshot of the stream and saves it to the `file` attribute [`EVENT`](./EVENT) string using &lt;id>.snapshot() | |

## Detector
The [`DETECTOR`](./Camera) is a child of [`CAMERA`](./Camera) or [`FILE`](./File) used to retrieve `text`, `barcode`, or `face` data from its parent's `file` or stream.

## Detector Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| id | string | n/a | Datasource id to allow binding | ✔ |
| source | string | any | the source of the image to detect, can be `any`, `stream`, or `image`. |  |
| type | string | n/a | the type of detection. Can be `barcode`, `face` or `text`. | ✔  |
| detected | event | n/a | The event string executed on a detection | |
| tryharder | bool | false | If the detector will try more often with more transforms on the image to attempt to read it. This is less preformant | |
| invert | bool | true | If the image or stream will be inverted during the read attempt. | |
| enabled | bool | n/a | If the detector is enabled. | |

## Examples

###### (*Camera With and IMAGE and INPUT to post and display*)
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

```

###### (*Camera*)
![Camera tied to an image and link](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CAMERA-figa.png)

###### (*QR Code Reader*)
![Camera interface](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CAMERA-figb.png)


### Other Widgets You May Find Useful
- [Datasources](./Datasources)
- [BUTTON](./Button)  
- [BARCODE](./Barcode)
- [BIOMETRIC](./Biometric)
- [OCR](./OCR)
