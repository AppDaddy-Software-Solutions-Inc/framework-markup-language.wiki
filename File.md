## Overview

The [`FILE`](./File) widget is a `datasource` that opens the native filepicker allowing the user to store a single or multiple files. When a file is chosen, [`FILE`](./File) encodes the file in base 64 and stores the data within itself.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
Anywhere the user needs to choose a file.

#### Ideals:
- For selecting and including files that can be any format, including images.

#### Restrictions:
- You should never use an `evaluation` or `event` the `file` attribute of [`FILE`](./File) as it is not performant to parse an entire base64 string.
- In order to include the file in a [`FORM`](./Form), a hidden [`INPUT`](./Input) bound to the [`FILE`](./File) value should be used.

##Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id          | string     | null   | The id of the widget used for databinding. |
| visible   | bool     | true   | Setting the widgets visibility. |
| mandatory      | bool     | false   | Alerts a user when trying to submit a form without checking the widget. |
| minimum       | int   | null   | The minimum amount of files the [`FILEPICKER`] will accept. |
| maximum      | int   | null   | The maximum amount of files the [`FILEPICKER`] will accept. |
| isempty | bool | true | Returns true if the list is empty. | |
| allow | string | '' | The filetype extensions allowed by the filepicker, comma seperated string. | |
| onsuccess       | string/Event   | null  |  The string of events the broker will execute upon a successful query.  |
| onfail          | string/Event   | null  |   The string of events the broker will execute upon a failed query.  |
| autoexecute         | bool   | true      |   If the widget will fire when the template is first opened or on url change |
| type            | string   | null   | `replace`, `lifo`, `fifo`, `append`, `prepend`. Defines the data aggregation strategy for data returned from initial and subsequent calls. `replace` (default) replaces all data after each subsequent call. `lifo` (last in first out), `fifo` (first in first out), `append` and `prepend` are all used in conjunction with the `maxrecords` attribute |
| maxrecords      | int    | 10000   | The maximum number of data rows |
   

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
| start() || Starts the filepicker. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.start() | |
| stop() || Stops the filepicker. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.stop() | |
| clear() || Clears the file data. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.clear() | |

## Properties
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| rowcount        | int    | 0 | The number of records in the data bindable |
| status          | string | `idle`  | The status of the broker, returns `error`, `success` or `idle`. |
| statusmessage   | string | null  | Returns a status message. |
| statuscode      | string | null  | Returns the http status code. |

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

An example of [`FILE`](./File) tied to a button.
###### (*fig. a*)

![File Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/FILE-figa.png)
###### (*img. a*)

## Other Widgets You May Find Useful:
- [Datasources](./Datasources)

