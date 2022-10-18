## Overview

- [Overview](#overview)
  - [Base Attributes](#base-attributes)
  - [Static Databrokers](#static-databrokers)
  - [HTTP Request Databrokers](#http-request-databrokers)
    - [HTTP Bindable properties](#http-bindable-properties)
  - [TCP Databrokers](#tcp-databrokers)
    - [MQTT Bindable properties](#mqtt-bindable-properties)
  - [Device Databrokers](#device-databrokers)
  - [Media Detector Databrokers](#media-detector-databrokers)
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
| Name            | Type       | Req |
|-----------------|------------|:---:|
| type            | String     | ✔️ |
| timetolive      | String/Int |     |
| timetoidle      | Int        |     |
| autoexecute     | Boolean    |     |
| autoquery       | Boolean    |     |
| onsuccess       |Event String|     |
| onfail          |Event String|     |
| maxrecords      | Int        |     |
| root            | String     |     |

### Static Databrokers

- [`DATA`](#data)
  
### HTTP Request Databrokers

- [`DELETE`](#delete)
- [`GET`](#get)
- [`POST`](#post)
- [`PUT`](#put)
  
#### HTTP Bindable properties
| Name            | Type   |
|-----------------|--------|
| statuscode      | Int    |
| statusmessage   | String |

### TCP Databrokers
These databrokers don't fall under the HTTP Request
- [`MQTT`](#mqtt)
- [`SOCKET`](#socket)

#### MQTT Bindable properties
| Name   | Type   |
|--------|--------|
| topic  | String |
| body   | String |
  
### Device Databrokers

- [`CAMERA`](#camera)
- [`FILE`](#file)
- [`GPS`](#gps)
- [`NFC`](#nfc)
- [`BEACON`](#beacon)
### Media Detector Databrokers

- [`BARCODE`](#barcode)
- [`BIOMETRICS`](#biometrics)
- [`TEXT`](#text)

## Brokers
### DATA
`DATA` is a static databroker, its useful for quick prototyping or to hold a list of data that multiple widgets may want to access to without having to go out to an interface.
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