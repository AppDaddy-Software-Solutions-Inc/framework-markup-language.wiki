## **&lt;CAMERA/>** : [**Widget**](./Widget) : [**File**](./File)

The &lt;CAMERA/> widget is somewhat unique in that it is both a display widget and a [file](./File) data source. 

Other widgets like [&lt;IMAGE/>](./Image) can use &lt;CAMERA/> to display <b>snapshot</b>'s taken from the camera.

On <b>desktop</b> and on <b>web</b>, the &lt;CAMERA/> widget attempts to connect to the attached or embedded device's <b>webcam</b>. On <b>mobile</b> devices, the &lt;CAMERA/> widget attempts to connect to the device's internal <b>camera</b>.     

Image transforms such as [&lt;CROP/&gt;](./Crop), [&lt;FLIP/&gt;](./Flip), [&lt;GRAYSCALE/&gt;](./GrayScale) and [&lt;RESIZE/&gt;](./Resize) can be nested inside of the &lt;CAMERA/> itself or inside of other connected [data sources](./DataSource) to manipulate the photo.

The &lt;CAMERA/> widget must be in a visible area on the stack. If in <b>fullscreen</b> mode, it must be a direct child of the FML [template](./FML) at the top position of the [&lt;STACK/>](./Stack)

For performance reasons, [evaluations](./Eval) and [events](./Event) should avoid binding to the &lt;CAMERA/>'s <b>value</b>.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| controls        | bool   | true    | Show the default shutter button | |  

## Properties
| Name            | Default | Description |
|-----------------|---------|-------------|
| data            |         | References the saved picture [file](./File). Use <b>{data.property}</b> or <b>{id.data.property}</b> [binding](./DataBinding) syntax to access the files properties where <b>id</b> is the id of the camera and <b>property</b> is the <b>name</b> of the [file](./File) property.  |

## Events
| Name            | Description |
|-----------------|-------------|
| oninitialized | A list of `;` separated [event](./Events)'s to [evaluate](./Eval) and execute when the camera is first initialization | |

## Methods
| Name            | Description |
|-----------------|-------------|
| start           | Launches the onboard or attached camera and displays the cameras video display stream. |
| stop            | Stops the camera's video display stream. |
| snapshot        | Takes a snapshot (picture) of the current video display screen and saves it to [file](./File) |

## Examples

###### Example #1 : Camera With a picture-in-picture [&lt;IMAGE/>](./Image) and [&lt;FORM/>](./Form)
```xml
  <POST id="ds1" url="https://fml.dev/api/demo/user/image" onsuccess="alert('success','{ds1.statusmessage}')" onfail="alert('error','{ds1.statusmessage}')">
    <BODY>
    <![CDATA[
    <User>
      <email>test@imageupload.com</email>
      <picture>{wc1.data.file}</picture>
    </User>
    ]]>
    </BODY>
  </POST>

  <VAR id="istaking" value="true"/>
  <VAR id="browser" value="={SYSTEM.useragent} != desktop"/>

  <POS left="0" right="0" top="0" bottom="0">
      <BUSY id="b1" visible="true" size="48"/>
  </POS>
    
    <!-- Main Camera -->
  <CAMERA id="wc1" oninitialized="istaking.set(false)" onsuccess="ds1.start();" onfail="alert('We were unable to access your camera, please enter your details or try again.')" enabled="=!{ds1.busy}" width="100%" height="100%" controls="true">

    <!-- Picture in Picture -->
    <PAD all="25">
            <BOX expand="false" width="200" border="all" pad="10" radius="5" visible="=!noe({wc1.data.file})">
        <IMAGE url="{wc1.data.file}"/>
      </BOX>
    </PAD>

    <BOX center="true">
      <BUSY id="busy" visible="{ds1.busy}" width="100%" height="100%"/>
    </BOX>

  </CAMERA>
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/camera-example1.xml)

### Other Widgets You May Find Useful
- [Evaluations](./Eval)
- [Data Sources](./Datasource)
- [File](./File)
- [&lt;CROP/&gt;](./Crop)
- [&lt;FLIP/&gt;](./Flip)
- [&lt;GRAYSCALE/&gt;](./GrayScale)
- [&lt;RESIZE/&gt;](./Resize)