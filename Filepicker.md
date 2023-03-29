## Overview

The [`FILEPICKER`](./Filepicker) widget is a `datasource` that opens the native filepicker allowing the user to store a single or multiple files. When a file is chosen, [`FILEPICKER`](./Filepicker) encodes the file in base 64 and stores the data within itself.

#### Table of Contents <!-- omit in toc -->
- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Data Point](#data-point)
- [Attributes (Data Specific)](#attributes-data-specific)
- [Methods (Data Specific)](#methods-data-specific)
- [Events](#events)
- [Detector](#detector)
- [Detector Attributes](#detector-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)


## Usage
Anywhere the user needs to choose a file.

#### Ideals:
- For selecting and including files that can be any format, including images.

#### Restrictions:
- You should never use an `evaluation` or `event` on the `file` attribute of [`FILEPICKER`](./Filepicker) as it is not performant to parse an entire base64 string.
- In order to include the file in a [`FORM`](./Form), a hidden [`INPUT`](./Input) bound to the [`FILEPICKER`](./Filepicker) value should be used.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id          | string     | null   | The id of the widget used for databinding. |
| enabled | bool | true | If the datasource is enabled. | |
| allow | string | '' | The filetype extensions allowed by the filepicker, comma seperated string. | |
| onsuccess       | string/Event   | null  |  The string of events the broker will execute upon a successful query.  |
| ondismissed    | string/Event   | null  |  The string of events the broker will execute upon dismissal of its picker window.  |
| onfail          | string/Event   | null  |  The string of events the broker will execute upon a failed query.  |
| autoexecute         | bool   | false      |  If the widget will fire when the template is first opened or on url change |
| type            | string   | null   | `replace`, `lifo`, `fifo`, `append`, `prepend`. Defines the data aggregation strategy for data returned from initial and subsequent calls. `replace` (default) replaces all data after each subsequent call. `lifo` (last in first out), `fifo` (first in first out), `append` and `prepend` are all used in conjunction with the `maxrecords` attribute |
| *maxrecords      | int    | 1 | **WIP* The maximum number of data rows |
   
## Data Point
| Name            | Type   | Description |
|-----------------|--------|-------------|
| file || A pointer to the selected file. For performance reasons, file reads are deferred until the file contents are requested. This happens in the case where a selected image file is shown in an IMAGE widget, or when the file is uploaded as part of a [`DATASOURCE`](./Datasources) posting body. Files pointers are rendered as Base64 encoded DataUri's| |
| name || The name of the image file specified by the device. | |
| type || The mimeType of the file. | |
| size || The size of the file. | |
| extension || The extension type of the file. | |
| text || The file text. Used when displaying a file in an [`TEXT`](./Text) or [`INPUT`](./Input) widget for example. | |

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
| start() || Starts the filepicker. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.start() | |
| stop() || Stops the filepicker. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.stop() | |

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

```xml
<FML>
	<COL halign="center" visible="=noe({formdata.data.F20060})">
		<FILEPICKER allow=".png,.jpg,.jpeg" id="f1" onsuccess="toast('Image uploaded')" onfail="toast('Upload error, please retry')"/>
		<BUTTON onclick="f1.start();">

			<BOX expand="false" maxwidth="300" border="all" bordercolor="=!noe({f1.data.file}) ? green : 'orange'" padd="20">

				<ICON icon="camera" visible="=noe({f1.data.file})"/>
				<IMAGE width="250" url="={f1.data.file}" visible="=!noe({f1.data.file})"/>
			</BOX>

		</BUTTON>
		<TEXT value="Image captured, tap to retake" color="grey" visible="=!noe({f1.data.file})"/>
	</COL>
</FML>
```

An example of [`FILEPICKER`](./Filepicker) tied to a button.
###### (*fig. a*)


![FilepickerExample](https://fml.dev/images/docs/FILE-figa.png)
###### (*img. a*)

## Other Widgets You May Find Useful:
- [Datasources](./Datasources)

