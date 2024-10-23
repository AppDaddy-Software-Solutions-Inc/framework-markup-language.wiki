## **&lt;FILEPICKER/>** : : [**Widget**](./Widget) : [**File**](./File)

The &lt;FILEPICKER/> widget is somewhat unique in that is used both as a visual widget as well as a [file](./File) data source. 

The &lt;FILEPICKER/> widget opens the native filepicker allowing the user to select a file. 

#### Restrictions:
- You should never use an `evaluation` or `event` on the `file` attribute of [`FILEPICKER`](./Filepicker) as it is not performant to parse an entire base64 string.
- In order to include the file in a [`FORM`](./Form), a hidden [`INPUT`](./Input) bound to the [`FILEPICKER`](./Filepicker) value should be used.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| allow | string | '' | The filetype extensions allowed by the filepicker, comma seperated string. | |


## Events
| Name            | Type   | Description |
|-----------------|--------|-------------|
| start() || Starts the filepicker. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.start() | |
| stop() || Stops the filepicker. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.stop() | |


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

