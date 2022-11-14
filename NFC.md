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
| id          | string     | null   | The id of the widget used for databinding. |
| method | string     | read | `Read` or `write`. |
| enabled | bool | true | If the datasource is enabled. | |
| onsuccess       | string/Event   | null  |  The string of events the broker will execute upon a successful query.  |
| onfail          | string/Event   | null  |  The string of events the broker will execute upon a failed query.  |
| autoexecute         | bool   | true      |  If the widget will fire when the template is first opened or on url change |
| type            | string   | null   | `replace`, `lifo`, `fifo`, `append`, `prepend`. Defines the data aggregation strategy for data returned from initial and subsequent calls. `replace` (default) replaces all data after each subsequent call. `lifo` (last in first out), `fifo` (first in first out), `append` and `prepend` are all used in conjunction with the `maxrecords` attribute |
| maxrecords      | int    | 1 | The maximum number of data rows |


## Data Bindables
| Name            | Type   | Description |
|-----------------|--------|-------------|
| serial || The serial number of the NFC. | |
| payload || The payload of the NFC. | |
| value || The value of the entire broker data packet. | |
| url parameters** || if a url is the resulting read of the NFC, all parameters after the ? are bindable. | |

## Events
| Name            | Type   | Description |
|-----------------|--------|-------------|
| start() || Starts listening. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.start() | |
| stop() || Stops listening. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.stop() | |
| clear() || Clears the NFC data. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.clear() | |

## Examples

```xml
<NFC id="DB1"/>
<BOX>
		<BOX height="80" />
		<TEXT label="Read Result: {DB1.data.serial}"  color="black" size="11"/>
		<TEXT label="Read Result: {DB1.data.payload}" color="black" size="11"/>
		<TEXT label="Read Result: {DB1.data.99}"      color="black" size="11"/>
</BOX>
```
An example outlining a bindable uri field called '99' in the NFC data.

### Other Widgets You May Find Useful
- [Datasources](./Datasources)
- [`CALC`](./Calc)
- [`PIVOT`](./Pivot)
- [`SORT`](./Sort)