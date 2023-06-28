## Overview

Data from datasources and widget data are desterilized as a list of values of the repeated element (which is set by the root), which is then traversed down and stored as maps. When referring to {'the id of the widget'.data.'the key of the field we want the value from'}

- [Overview](#overview)
  - [Base Attributes](#base-attributes)
  - [Usage](#usage)
  - [Restrictions](#restrictions)
  - [Datasources:](#datasources)
    - [Static Datasources](#static-datasources)
    - [HTTP Request Datasources](#http-request-datasources)
    - [TCP Datasources](#tcp-datasources)
    - [Device Datasources](#device-datasources)
    - [Media Detector Datasources](#media-detector-datasources)

### Base Attributes
| Name            | Type       | Description       | Req |
|-----------------|------------|------------|:---:|
| type            | string     | Datasource type     | ✔️ |
| ttl             | string/Int | time to live |     |
| tti             | int        | time to idle        |     |
| autoexecute     | boolean    | call source on template open    |     |
| autoquery       | boolean    | call source on timer    |     |
| onsuccess       |Event String|Event to execute when successful|     |
| onfail          |Event String|Event to execute when not successful|     |
| maxrecords      | int        | results count to return        |     |
| root            | string     | The root will create a datamap from the element name's value|     |
| background | bool | True by default. If the datasource is still listening when another page is put on the stack.|     |

### Usage
-
### Restrictions
-

### Datasources:
#### Static Datasources

- [`DATA`](./data)
  
#### HTTP Request Datasources

- [`DELETE`](./delete)
- [`GET`](./get)
- [`POST`](./post)
- [`PUT`](./put)

#### TCP Datasources
These Datasources don't fall under the HTTP Request
- [`MQTT`](./mqtt)
- [`SOCKET`](./socket)
  
#### Device Datasources

- [`CAMERA`](./camera)
- [`FILE`](./file)
- [`GPS`](./gps)
- [`NFC`](./nfc)
- [`BEACON`](./beacon)
#### Media Detector Datasources

- [`BARCODE`](./barcode)
- [`BIOMETRICS`](./biometrics)
- [`OCR`](./ocr)
