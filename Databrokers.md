## Overview

- [Overview](#overview)
  - [Base Attributes](#base-attributes)
  - [Http](#http)
    - [Http Bindable properties](#http-bindable-properties)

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

### Http

- [`DATA`](./Data)
- [`DELETE`](./Delete)
- [`GET`](./Get)
- [`POST`](./Post)
- [`PUT`](./Put)
  
#### Http Bindable properties
| Name            | Type   |
|-----------------|--------|
| statuscode      | Int    |
| statusmessage   | String |