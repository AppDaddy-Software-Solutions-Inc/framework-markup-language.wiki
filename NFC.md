## Overview  <!-- omit in toc -->
The [`NFC`](./NFC) Datasource is a custom Data Widget that returns nfc data from the device hardware that can be read or written to. Data read by the [`NFC`](./NFC) widget can be bound to, including serialized url attributes.

#### Table of Contents <!-- omit in toc --> 
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Properties](#properties)
- [Examples](#examples)
	- [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`NFC`](./NFC) is used to read, write and display NFC tag data on an NFC capable device.

#### Ideals:
 - [`NFC`](./NFC) can both read and write to tags using the `method` attribute.
 - [`NFC`](./NFC) can be bound to an embedded uri value in the tag data. 
 - NFC readers are currently only available in mobile devices that support them. 

#### Restrictions: 

 - NFC can only be enabled on devices with an NFC reader. 

## Properties

##Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | string     | null   | The id of the widget used for databinding. |
| method          | string     | read | `read` or `write` |
| enabled         | bool       | true | If the datasource is enabled. | |
| onsuccess       | string/Event   | null  |  events the broker will execute upon a successful read or write  |
| onfail          | string/Event   | null  |  events the broker will execute if the read or write operation fails  |
| autoexecute     | bool     | true   |  if the NFC read/write operation will happen automatically at startup |
| received  | int | The number of NFC tags read. | |
| serial  | string | The serial# of the last NFC tag read. | |
| payload | string | The textual contents of the last NFC tag read. | |


## Data Bindables
| Name            | Type   | Description |
|-----------------|--------|-------------|
| data    | list[map] | If the payload is encoded as valid json, xml or url it is deserialized and addressable using [`DOTNOTATION`](./Databinding), otherwise a simple map of "id", "serial" and "payload" | |
| type            | string   | null   | `replace`, `lifo`, `fifo`, `append`, `prepend`. Defines the data aggregation strategy for data returned from initial and subsequent calls. `replace` (default) replaces all data after each subsequent call. `lifo` (last in first out), `fifo` (first in first out), `append` and `prepend` are all used in conjunction with the `maxrecords` attribute |
| maxrecords      | int    | 1 | The maximum number of data rows to retain in the `data` bindable. Works in concert with the `type` attribute |


## Events
| Name            | Type   | Description |
|-----------------|--------|-------------|
| start() || If `method` = "read" (default), the NCF starts listening for NCF taps. If `method` = "write", the NCF starts the write operation using the NCF `body`. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.start() | |
| read() || If `method` = "read" (default), the NCF starts listening for NCF taps. If `method` = "write", this operation is ignored. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.read()  | |
| write(message) | string | If `method` = "write", the `message` passed is written to the tag. If the message is null, the NFC `body` is used. If `method` = "read", this operation is ignored. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.write('some text to write')  | |
| stop()  || If `method` = "read" (default), the NCF stops listening for NCF taps. If `method` = "write", the NCF cancels the write operation. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.stop() | |
| clear() || Clears the `data` bindable. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.clear() | |

## Examples

#### Example #1 (NFC tag body encoded as json)

```xml
<NFC id="DB1"/>

<BOX height="80" />
  <TEXT label="Reads: {DB1.received}"  color="black" size="11"/>
  <TEXT label="Last Tag#: {DB1.serial}"  color="black" size="11"/>
  <TEXT label="Last Tag: {DB1.payload}" color="black" size="11"/>

  <!-- NCF tag body is encoded as a valid json string -->
  <!-- { "book" : { "sku" : "1222345-1", "name" : "Tesla, SpaceX, and the Quest for a Fantastic Future", "author" : "Elon Musk" } } -->
  <TEXT label="Read Result: {DB1.data.book.sku}" color="black" size="11"/>
  <TEXT label="Read Result: {DB1.data.book.name}" color="black" size="11"/>
  <TEXT label="Read Result: {DB1.data.book.author}" color="black" size="11"/>
</BOX>
```

#### Example #2 (NFC tag body encoded as a uri)

```xml
<NFC id="DB1"/>

<BOX height="80" />
  <TEXT label="Reads: {DB1.received}"  color="black" size="11"/>
  <TEXT label="Last Tag#: {DB1.serial}"  color="black" size="11"/>
  <TEXT label="Last Tag: {DB1.payload}" color="black" size="11"/>

  <!-- NCF tag body is encoded as a uri -->
  <!-- sku=1222345-1&name=Tesla, SpaceX, and the Quest for a Fantastic Future&author=Elon Musk -->
  <TEXT label="Read Result: {DB1.data.sku}" color="black" size="11"/>
  <TEXT label="Read Result: {DB1.data.name}" color="black" size="11"/>
  <TEXT label="Read Result: {DB1.data.author}" color="black" size="11"/>
</BOX>
```

#### Example #3 (NFC tag body is a simple string)

```xml
<NFC id="DB1"/>

<BOX height="80" />
  <TEXT label="Reads: {DB1.received}"  color="black" size="11"/>
  <TEXT label="Last Tag#: {DB1.serial}"  color="black" size="11"/>
  <TEXT label="Last Tag: {DB1.payload}" color="black" size="11"/>

  <!-- NCF tag body is encoded as a simple string -->
  <!-- 1222345-1 Tesla, SpaceX, and the Quest for a Fantastic Future Elon Musk -->
  <TEXT label="Read Result: {DB1.data.serial}" color="black" size="11"/>
  <TEXT label="Read Result: {DB1.data.payload}" color="black" size="11"/>
</BOX>
```

### Other Widgets You May Find Useful
- [Datasources](./Datasources)
- [`CALC`](./Calc)
- [`PIVOT`](./Pivot)
- [`SORT`](./Sort)