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
This example shows how to select an image from a filepicker, mantain the original image in "fp1" and transform the chosen image using [`CROP`](./Crop).

Partial solution (important bits)

```xml
<FML>
<FILEPICKER id="fp1" allow=".jpg,.png">
	<DATA id="ds1">
		<CROP source="{fp1.data.file}" x="{x}" y="{y}" width="{w}" height="{h}"/>	
	</DATA>
</FILEPICKER>
</FML>
```

Full Example

```xml
<FML>
    <!-- File Picker Data Source -->
    <FILEPICKER id="fp1" allow=".jpg,.png">
        <DATA id="ds1">
            <CROP source="{fp1.data.file}" x="{x}" y="{y}" width="{w}" height="{h}"/>   
        </DATA>
    </FILEPICKER>

    <PAD top="20"/>

    <!-- This is the original image -->
    <TEXT size="12" label="ORIGINAL"/>
    <BOX expand="false" width="200" border="all" pad="10" radius="5" layout="stack" center="true">
        <IMAGE url="{fp1.data.file}"/>
        <BUSY visible="{ds2.busy}" size="30"/>
    </BOX>
    <PAD top="10"/>
    <TEXT size="12" label="CROPPED"/>

    <!-- This is the transformed image -->
    <BOX expand="false" width="200" border="all" pad="10" radius="5" layout="stack" center="true">
        <IMAGE url="{ds1.data.file}"/>
        <BUSY visible="{ds1.busy}" size="30"/>
    </BOX>

    <PAD top="10"/>

    <ROW expand="false">
    
        <!-- user specified offsets --> 
        <INPUT id="x" hint="x offset" value="0"   allow="0-9" width="60"/>
        <PAD left="2"/>
        <INPUT id="y" hint="y offset" value="0"   allow="0-9" width="60"/>

        <!-- user specified width and height -->
        <PAD left="2"/>
        <INPUT id="w" hint="width"    value="100" allow="0-9" width="60"/>
        <PAD left="2"/>
        <INPUT id="h" hint="height"   value="100" allow="0-9" width="60"/>
        
    </ROW>

    <PAD top="10"/>

    <LINK onclick="fp1.start()">
        <ICON icon="add_a_photo" visible="=!{fp1.busy}"/>
    </LINK>         
</FML>
```
![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/image-transforms-example1.xml?title=Image&nbsp;Crop)

### Other Widgets You May Find Useful
- [GRAYSCALE](./Grayscale)  
- [FLIP](./Flip)
- [RESIZE](./Resize)
- [CAMERA](./Camera)
- [FILEPICKER](./FilePicker)
- [Datasource](./DataSources)
