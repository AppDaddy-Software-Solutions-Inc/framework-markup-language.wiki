## **&lt;CAMERA/>** : [**Widget**](./Widget) : [**File**](./File)

The &lt;CAMERA/> widget is somewhat unique in that is used both as a visual widget as well as a [file](./File) data source. 

Other widgets like [&lt;IMAGE/>](./Image) can use &lt;CAMERA/> to display <b>snapshot</b>'s taken from the camera.

On <b>desktop</b> and on <b>web</b>, the &lt;CAMERA/> widget attempts to connect to the attached or embedded device's <b>webcam</b>. On <b>mobile</b> devices, the &lt;CAMERA/> widget attempts to connect to the device's internal <b>camera</b>.     

Image transforms such as [&lt;CROP/&gt;](./Crop), [&lt;FLIP/&gt;](./Flip), [&lt;GRAYSCALE/&gt;](./GrayScale) and [&lt;RESIZE/&gt;](./Resize) can be nested inside of the &lt;CAMERA/> itself or inside of other connected [data sources](./DataSource) to manipulate the photo.

Image detectors such as [&lt;BARCODE/&gt;](./Barcode), and [&lt;OCR/&gt;](./OCR) nested inside of the &lt;CAMERA/> widget can be used to perform machine learning tasks like barcode detection and text recognition.

The &lt;CAMERA/> widget must be in a visible area on the stack. If in <b>fullscreen</b> mode, it must be a direct child of the [`TEMPLATE`](./Template) at the top position of the [&lt;STACK/>](./Stack)

For performance reasons, [Evaluations](./Eval) and/or [events](./Event) based on the &lt;CAMERA/>'s <b>value</b> is not recommended.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| controls        | bool   | true    | Show the default shutter button | |  

## Properties
| Name            | Default | Description |
|-----------------|---------|-------------|
| data            |         | References the [file](./File) saved when a picture is taken. Use <b>{data.property}</b> or <b>{id.data.property}</b> [binding](./DataBinding) syntax to access the files properties where <b>id</b> is the id of the camera and <b>property</b> is the <b>name</b> of the [file](./File) property.  |

## Events
| Name            | Description |
|-----------------|-------------|
| oninitialized | A list of `;` seperated [Event](./Event)'s to execute when the camera is first initialization | |

## Methods
| Name            | Description |
|-----------------|-------------|
| start           | Launches the onboard or attached camera and displays the cameras video display stream. |
| stop            | Stops the camera's video display stream. |
| snapshot        | Takes a snapshot (picture) of the current video display screen and saves it to [file](./File) |

## Detector
The [`DETECTOR`](./Camera) is a child of [`CAMERA`](./Camera) or [`FILE`](./File) used to retrieve `text`, `barcode`, or `face` data from its parent's `file` or stream. Currently only works in mobile or mobile-browser platforms.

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

		<BUTTON onclick="c1.visible.set(true);c1.stop();">
			<BOX expand="false" border="all" bordercolor="=!noe({c1.data.file}) ? green : 'red'" pad="20">
				<ICON icon="camera" visible="=noe({c1.data.file})"/>
				<IMAGE url="{c1.data.file}" visible="=!noe({c1.data.file})"/>
			</BOX>
		</BUTTON>

		<TEXT value="Image captured, tap to retake" color="grey" visible="=!noe({c1.data.file})"/>
	</COL>
	<INPUT id="F20060" visible="false" post="true" value="={c1.data.file}"/>
        <!--CAMERA MUST be in the outer most level of the stack to appear full screen-->
	<CAMERA id="c1" visible="false" onsuccess="c1.visible.set(false);c1.stop();" onfail="toast('Camera error, please retry')" enabled="{c1.visible}">
		<POS right="0">
			<BUTTON onclick="c1.visible.set(false);c1.stop();">
				<ICON icon="close" color="white"/>
			</BUTTON>
		</POS>
	</CAMERA>
</FML>

```

###### (*Camera*)
![Camera tied to an image and link](https://fml.dev/images/docs/CAMERA-figa.png)

###### (*QR Code Reader*)
![Camera interface](https://fml.dev/images/docs/CAMERA-figb.png)


### Other Widgets You May Find Useful
- [Evaluations](./Eval)
- [Datasources](./Datasource)
- [BUTTON](./Button)  
- [BARCODE](./Barcode)
- [BIOMETRIC](./Biometric)
- [OCR](./OCR)
- **[&lt;CROP/&gt;](./Crop)**
- **[&lt;FLIP/&gt;](./Flip)**
- **[&lt;GRAYSCALE/&gt;](./GrayScale)**
- **[&lt;RESIZE/&gt;](./Resize)**