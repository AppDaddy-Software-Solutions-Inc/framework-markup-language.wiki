## **&lt;CAMERA/>** : [**Widget**](./Widget) : [**File**](./File)

The &lt;CAMERA/> widget is somewhat unqiue in that is both a visual display widget as well as a [file](./File) based [data source](./Datasource). 

Other widgets like [&lt;IMAGE/>](./Image) can use &lt;CAMERA/> to display <b>snapshots</b> taken from the camera.

On <b>desktop</b> and on <b>web</b>, the &lt;CAMERA/> widget attempts to connect to the attached or embedded device's <b>webcam</b>. On <b>mobile</b> devices, the &lt;CAMERA/> widget attempts to connect to the device's internal <b>camera</b>.     

The &lt;CAMERA/> widget must be in a visible area on the stack. If in <b>fullscreen</b> mode, it must be a direct child of the [`TEMPLATE`](./Template) at the top position of the [&lt;STACK/>](./Stack)

For performance reasons, [Evaluations](./Eval) and/or [events](./Event) based on the &lt;CAMERA/>'s <b>value</b> is not recommended.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| controls        | bool   | true    | Show the default shutter button | |  

## Properties
| Name            | Default | Description |
|-----------------|---------|-------------|
| data            |         | References the [**File**](./File) image saved when a pciture is taken. Use <b>{data.property}</b> [binding](./DataBinding) syntax to access the files properties.      |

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

## Data Point
| Name            | Type   | Description |
|-----------------|--------|-------------|
| file || The base64 string representing the file. | |
| name || The name of the image file specified by the device. | |
| type || The mimeType of the file. | |
| size || The size of the file. | |
| extension || The extension type of the file. | |

## Attributes (Data Specific)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| **data**        | List[`Data Point`] |   | Addressable using [`DOTNOTATION`](./Databinding). Example: &lt;id>.data.file, &lt;id>.data.name  |
| queueType       | string   | replace   | `replace`, `lifo`, `fifo`, `append`, `prepend`. Defines the data aggregation strategy for data returned from initial and subsequent calls. `replace` (default) replaces all data after each subsequent call. `lifo` (last in first out), `fifo` (first in first out), `append` and `prepend` are all used in conjunction with the `maxrecords` attribute |
| maxrecords      | int    | 10000   | The maximum size `data` can grow to. This works in concert with `type` |
| root            | string   | |   The root tag that defines the repeatable items in `data`. This can be a nested field. If not specified, the list is segmented by the first repeatable element found in the data set  |
| ttl             | int(s,m,h)   | 0s       |   `Time to Live` caches data in the local persistent `HIVE` database for the period specified. This saves requerying data that changes infrequently  |
| rowcount        | int    | 0       | The number of records in `data` |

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
| start() || Starts the camera. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.start() | |
| stop() || Stops the camera. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.stop() | |
| clear() || Clears the cameras image data. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.clear() | |
| snapshot() || Takes a snapshot of the stream and saves it to the `file` attribute [`EVENT`](./EVENT) string using &lt;id>.snapshot() | |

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
