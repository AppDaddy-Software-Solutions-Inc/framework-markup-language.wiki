## **File** : [**DataSource**](./DataSource)

The file datasource is used to capture information from both the [&lt;CAMERA/>](./Camera) and [&lt;FILEPICKER/>](./FilePicker) widgets. It is <u>never</u> used directly. 

Typically, access to a files properties are done through the containing widgets <b>data</b> property using <b>{data.property}</b> [binding](./DataBinding) syntax, where <b>property</b> is property's <b>name</b> as shown below.

Image detectors such as [&lt;BARCODE/&gt;](./Barcode), and [&lt;OCR/&gt;](./OCR) nested inside of the &lt;CAMERA/> widget can be used to perform machine learning tasks like barcode detection and text recognition. 

## Properties
| Name            | Values | Default | Description |
|-----------------|--------|---------|-------------|
| file            | string |         | The [base64 encoded](https://www.base64encode.org/enc/url) file data url |
| type            | string |         | The file's mime type | 
| size            | int    |         | The size in bytes of the file | 
| name            | string |         | The file's full name including the file extension |
| extension       | string |         | The file's extension | |
