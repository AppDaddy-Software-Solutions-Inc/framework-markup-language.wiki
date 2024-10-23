## **File** : [**DataSource**](./DataSource)

The file datasource is used to capture information from both the [&lt;CAMERA/>](./Camera) and [&lt;FILEPICKER/>](./FilePicker) widgets.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|

## Properties
| Name            | Values | Default | Description |
|-----------------|--------|---------|-------------|
| file            | string |         | The base64 represntaion of the file |
| type            | string |         | The file content mime type | 
| size            | int    |         | The size in bytes of the file | 
| name            | string |         | The name of the file inclduing the extension |
| extension       | string |         | The file extension | |

## Events
| Name            | Description |
|-----------------|-------------|
|                 |             | 

## Methods
| Name            | Description |
|-----------------|-------------|
|                 |             |


## Data Point
| Name            | Type   | Description |
|-----------------|--------|-------------|
| file || The base64 string representing the file. | |
| name || The name of the image file specified by the device. | |
| type || The mimeType of the file. | |
| size || The size of the file. | |
| extension || The extension type of the file. | |


