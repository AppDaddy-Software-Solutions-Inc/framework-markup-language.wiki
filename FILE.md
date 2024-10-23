## **File** : [**DataSource**](./DataSource)

The file datasource is used to capture information from both the [&lt;CAMERA/>](./Camera) and [&lt;FILEPICKER/>](./FilePicker) widgets. Typically, file properties are accessed using <b>{data.property}</b> [binding](./DataBinding) syntax, where <b>property</b> is as shown below.

## Properties
| Name            | Values | Default | Description |
|-----------------|--------|---------|-------------|
| file            | string |         | The base64 represntaion of the file |
| type            | string |         | The file content mime type | 
| size            | int    |         | The size in bytes of the file | 
| name            | string |         | The name of the file inclduing the extension |
| extension       | string |         | The file extension | |
