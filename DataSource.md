## Datasource : [Widget](./Widget)

`Datasource` is an inherited class and cannot be created directly in markup.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| url             | string | null     | The url the data is sent to. | ✔ |
| autoexecute     | bool   | true      |   If the widget will fire when the template is first opened or on url change |
| autoquery       | int(s,m,h) | null | If set, the datasource executes on a timed frequency | | |
| tti             | int(s,m,h)   | 5s       |   The time the Datasources status will stay as anything but `idle`.  |
| online          | bool   | true      |  If connected to the internet, the transaction executes immediately in the foreground while the user waits for it to complete.   | 
| offline         | bool   | true      |  If offline="true" the transaction will be written to the persistent cache and executed at a future date by the [`POSTMASTER`](./POSTMASTER) service in the background. This executes immediately if connected to the internet, otherwise, it executes as soon as the device comes back into view of the web. |

## Properties
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| rowcount        | int    | 0 | The number of records in the data bindable |
| status          | string | `idle`  | The status of the broker, returns `error`, `success` or `idle`. |
| statusmessage   | string | null  | Returns a status message (usually from the response on an exception ). |
| statuscode      | string | null  | Returns the http status code. |

## Events
| Name            | Description |
|-----------------|-------------|
| onsuccess       | The string of events the broker will execute upon a successful query.  |
| onfail          | The string of events the broker will execute upon a failed query.  |

## Methods
| Name            | Description |
|-----------------|-------------|
| start() | Fires the datasource. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.start() |
| stop() | Stops the datasource. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.stop() | |
| clear() | Clears the datasource. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.clear() | 
| add(jsonOrXml, index) | Adds a new record defined in **jsonOrXml ** to **data** at the specified **index** in the list. If **index** is not specified, the record is added to the end of the list. | 
| copy(index, indexTo) | Copies the record at **index** in **data* to **indexTo**. If **indexTo** is not specified, the record is added to the end of the list. | 
| move(index, indexTo) | Moves the record at **index** in **data* to **indexTo**. If **indexTo** is not specified, the record is moved to the end of the list. | 
| reverse() | Reverses the list | 
| notify() | Manually notifies any listener of the datasource that **data** has changed  | 
| deleteFirst() | Deletes the first record in **data** | 
| deleteLast() | Deletes the last record in **data** | 
| deleteWhere(eval) | Deletes any record where **eval** equates to `true` | 
| forEach(eval) | Executes **eval** on each record in **data** | 

## Other Widgets You May Find Useful:
- [GET](./GET)
- [POST](./POST)
- [PUT](./PUT)
- [DELETE](./DELETE)
