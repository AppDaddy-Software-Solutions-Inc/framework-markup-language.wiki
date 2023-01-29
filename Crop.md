## Overview  <!-- omit in toc -->
The [`CROP`](./Crop) transform is used to transform an Image [Datasource](./Datasources). 

## Usage
[`CROP`](./Crop) is used to take an image as an input from a [`CAMERA`](./Camera), [`FILEPICKER`](./FilePicker) or Data Uri field and crop the image using the offset (x, y) position, width and height.

#### Ideals:
- To allow the user to take a posrtion of an image

#### Restrictions: 

## Attributes

| Name     | Type    | Default | Description | Req |
|----------|---------|---------|-------------|:---:|
| id        | string  |        | Datasource id to allow binding | ✔ |
| source    | string  |        | The field name of the image    | ✔ |
| enabled   | bool    | true   | If false, the transform is not applied | ✔ |
| x         | int     |   0    | The x offset from the top right corner of the source image   | |
| y         | int     |   0    | The y offset from the top right corner of the source image   | |
| width     | int     |        | The width in pixels to crop from the x,y offset |  ✔ |
| height    | int     |        | The height in pixels to crop from the x,y offset|  ✔ |

## Examples

### Example #1
This example shows how to select an image from,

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

### Other Widgets You May Find Useful
- [GRAYSCALE](./Grayscale)  
- [FLIP](./Flip)
- [RESIZE](./Resize)
- [CAMERA](./Camera)
- [FILEPICKER](./FilePicker)
- [Datasource](./DataSources)
