## Overview  <!-- omit in toc -->
The [`NFC`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Filter) databroker is a custom Data Widget that returns nfc data that is read or written on the device. Data read by the NFC widget can be bound to, including serialized url attributes.

#### Table Of Contents 
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
		- [Parent:](#parent)
		- [Children:](#children)
- [Widget Attributes](#widget-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*fig. b*)](#fig-b)
	- [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`NFC`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/NFC) is used to read, write and display NFC tag data on an NFC capable device.

#### Ideals:
 - NFC can both read and write to tags using the method= attribute.

 - NFC can be bound to an embedded uri value in the tag data. 

#### Restrictions: 

 - NFC can only be enabled on devices with an NFC reader. 

## Properties

| Name    | Type    | Description |
|---------|---------|:-------------:|
| serial  | String | The serial number on the NFC tag. |
| payload | String/URI | The contents of the NFC tag. Can be bound to. |

## Examples

```xml
<NFC id="DB1"/>

<BOX>

		<CONTAINER height="80" />
		<TEXT label="Read Result: {DB1.serial}"  color="black" size="11"/>
		<TEXT label="Read Result: {DB1.payload}" color="black" size="11"/>
		<TEXT label="Read Result: {DB1.99}"      color="black" size="11"/>
</BOX>
```
An example outlining a bindable uri field called '99' in the NFC data.


### Other Widgets You May Find Useful
- [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker)
- [`CALC`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Calc)
- [`PIVOT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Pivot)
- [`SORT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Sort)