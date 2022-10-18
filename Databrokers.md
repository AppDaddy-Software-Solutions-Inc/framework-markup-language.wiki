## Overview

- [Overview](#overview)
  - [Base Attributes](#base-attributes)
  - [Static Databroker](#static-databroker)
  - [Http Databrokers](#http-databrokers)
    - [Http Bindable properties](#http-bindable-properties)
      - [DATA](#data)
        - [Example](#example)
      - [DELETE](#delete)
        - [Example](#example-1)
      - [GET](#get)
        - [Example](#example-2)
      - [POST](#post)
        - [Example](#example-3)
      - [PUT](#put)
        - [Example](#example-4)

### Base Attributes
| Name            | Type   | Req |
|-----------------|--------|:---:|
| type            | String     | ✔️ |
| timetolive      | String/Int |     |
| timetoidle      | Int        |     |
| autoexecute     | Boolean    |     |
| autoquery       | Boolean    |     |
| onsuccess       |Event String|     |
| onfail          |Event String|     |
| maxrecords      | Int        |     |
| root            | String     |     |

### Static Databroker

- [`DATA`](#data)
  
### Http Databrokers

- [`DELETE`](#delete)
- [`GET`](#get)
- [`POST`](#post)
- [`PUT`](#put)
  
#### Http Bindable properties
| Name            | Type   |
|-----------------|--------|
| statuscode      | Int    |
| statusmessage   | String |

##### DATA
###### Example
<details markdown="1">
  <summary>
    Show <b>DATA</b> Example
  </summary>

  ```xml
    <DATA id="MONTHS" root="DATA">
        <VALUE>
            <![CDATA[<SET>
                <DATA>
                    <month>January</month>	
                </DATA>
                <DATA>
                    <month>February</month>
                </DATA>
                <DATA>
                    <month>March</month>
                </DATA>
                <DATA>
                    <month>April</month>
                </DATA>
                <DATA>
                    <month>May</month>
                </DATA>
                <DATA>
                    <month>June</month>
                </DATA>
                <DATA>
                    <month>July</month>
                </DATA>
                <DATA>
                    <month>August</month>
                </DATA>
                <DATA>
                    <month>September</month>
                </DATA>
                <DATA>
                    <month>October</month>
                </DATA>
                <DATA>
                    <month>November</month>
                </DATA>
                <DATA>
                    <month>December</month>
                </DATA>
            </SET>]]>
        </VALUE>
    </DATA>
  ```
</details>

##### DELETE
###### Example

##### GET
###### Example

##### POST
###### Example

##### PUT

###### Example