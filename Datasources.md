## Overview

- [Overview](#overview)
  - [Base Attributes](#base-attributes)
  - [Static Datasources](#static-datasources)
  - [HTTP Request Datasources](#http-request-datasources)
    - [HTTP Bindable properties](#http-bindable-properties)
  - [TCP Datasources](#tcp-datasources)
    - [MQTT Bindable properties](#mqtt-bindable-properties)
  - [Device Datasources](#device-datasources)
  - [Media Detector Datasources](#media-detector-datasources)
- [Brokers](#brokers)
  - [DATA](#data)
    - [Template Example](#template-example)
  - [DELETE](#delete)
    - [Example](#example)
  - [GET](#get)
    - [Example](#example-1)
  - [POST](#post)
    - [Example](#example-2)
  - [PUT](#put)
    - [Example](#example-3)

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
| root            | string     | narrow the results down to a scoped level|     |

### Static Datasources

- [`DATA`](#data)
  
### HTTP Request Datasources

- [`DELETE`](#delete)
- [`GET`](#get)
- [`POST`](#post)
- [`PUT`](#put)
  
#### HTTP Bindable properties
| Name            | Type   |
|-----------------|--------|
| statuscode      | int    |
| statusmessage   | string |

### TCP Datasources
These Datasources don't fall under the HTTP Request
- [`MQTT`](#mqtt)
- [`SOCKET`](#socket)

#### MQTT Bindable properties
| Name   | Type   |
|--------|--------|
| topic  | string |
| body   | string |
  
### Device Datasources

- [`CAMERA`](#camera)
- [`FILE`](#file)
- [`GPS`](#gps)
- [`NFC`](#nfc)
- [`BEACON`](#beacon)
### Media Detector Datasources

- [`BARCODE`](#barcode)
- [`BIOMETRICS`](#biometrics)
- [`OCR`](#ocr)

## Brokers
### DATA
`DATA` is a static Datasource, its useful for quick prototyping or to hold a list of data that multiple widgets may want to access to without having to go out to an interface.
For example we could use the static data to populate a [`SELECT`](./Select) on smaller screens and a [`GRID`](./Grid) on larger screens without having to add each piece of data to both `OPTION` & `ITEM` in the `SELECT` & `GRID` respectively.
#### Template Example
<details markdown="1">
  <summary>
    Show <code>DATA</code> Example
  </summary>

  ```xml
    <DATA id="MONTHS" root="SET.OBJ">
        <VALUE>
            <![CDATA[<SET>
                <OBJ>
                    <month>January</month>	
                </OBJ>
                <OBJ>
                    <month>February</month>
                </OBJ>
                <OBJ>
                    <month>March</month>
                </OBJ>
                <OBJ>
                    <month>April</month>
                </OBJ>
                <OBJ>
                    <month>May</month>
                </OBJ>
                <OBJ>
                    <month>June</month>
                </OBJ>
                <OBJ>
                    <month>July</month>
                </OBJ>
                <OBJ>
                    <month>August</month>
                </OBJ>
                <OBJ>
                    <month>September</month>
                </OBJ>
                <OBJ>
                    <month>October</month>
                </OBJ>
                <OBJ>
                    <month>November</month>
                </OBJ>
                <OBJ>
                    <month>December</month>
                </OBJ>
            </SET>]]>
        </VALUE>
    </DATA>
  ```
</details>

### DELETE
#### Example

### GET
#### Example

### POST
#### Example

### PUT

#### Example