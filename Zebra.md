## Overview  <!-- omit in toc -->
The [`ZEBRA`](./Zebra) Datasource is a custom Data Widget that returns barcode data from a Zebra device's laser barcode scanner. Data read by the [`ZEBRA`](./Zebra) widget can be bound to.

#### Table of Contents <!-- omit in toc --> 
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Properties](#properties)
- [Examples](#examples)
	- [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`ZEBRA`](./Zebra) is used to read and display barcode data on a Zebra branded device with a laser barcode scanner.

#### Ideals:
 - [`ZEBRA`](./Zebra) can read any barcode tags using the Zebra Device scanner.
 - [`ZEBRA`](./Zebra) is much quicker than image recognition if equipped.
 - [`ZEBRA`](./Zebra) is easier to launch for the user if equipped.

#### Restrictions: 

  - If the device is not a Zebra scanner, or not equipped with the laser, [`CAMERA`](./Camera) can be used with a [`DETECTOR`](./Camera).


## Properties

##Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id          | string     | null   | The id of the widget used for databinding. |
| enabled | bool | true | If the datasource is enabled. | |
| onsuccess       | string/Event   | null  |  The string of events the broker will execute upon a successful query.  |
| onfail          | string/Event   | null  |  The string of events the broker will execute upon a failed query.  |
| autoexecute         | bool   | true      |  If the widget will fire when the template is first opened or on url change |
| type            | string   | null   | `replace`, `lifo`, `fifo`, `append`, `prepend`. Defines the data aggregation strategy for data returned from initial and subsequent calls. `replace` (default) replaces all data after each subsequent call. `lifo` (last in first out), `fifo` (first in first out), `append` and `prepend` are all used in conjunction with the `maxrecords` attribute |
| maxrecords      | int    | 1 | The maximum number of data rows |


## Data Bindables
| Name            | Type   | Description |
|-----------------|--------|-------------|
| format || The format of the barcode read. | |
| barcode || The value of the barcode read. | |

## Examples

```xml
<ZEBRA id="DB1"/>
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