## Overview  <!-- omit in toc -->
The [`BARCODE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Filter) databroker is a custom URL that returns barcode data that is read on the device. It can be accessed by using the url="barcode:\\\\LocalHost?" in the [DATABROKER] widget, and triggered by using the fire('ID') event.

#### Table Of Contents  <!-- omit in toc -->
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
The [`BARCODE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Filter) databroker is used to read, access, and display barcode data within a template. It uses the same `Properties` as [`DATABROKER`].

#### Ideals:
 - To read a BARCODE and access and/or send its data from a mobile device.

#### Restrictions: 
 - BARCODE only works on mobile.


## Bindings

| Name    | Type    |  Description  | 
|---------|---------|:-------------:|
| barcode | String  | The value of the barcode.  |
| format  | String  | The format of the barcode being scanned. |
| display | String  | The display characters of the barcode. |


## Examples


```xml
<DATABROKER id="BARCODE" url="barcode://localhost"/>
<FORM>
    <CARD padding="15">
        <COLUMN>     
            <TEXT label="Barcode" color="blue"/>
            <TEXT label="{BARCODE.barcode}" size="24"/>

            <TEXT label="Format" color="blue"/>
            <TEXT label="{BARCODE.format}" size="24"/>

            <TEXT label="Display Value" color="blue"/>
            <TEXT label="{BARCODE.display}" size="24"/>

            <BUTTON label="Scan A Barcode" onclick="fire('BARCODE')" color="grey"/>

        </COLUMN>
    </CARD>
</FORM>
```

### Other Widgets You May Find Useful
- [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker)
- [`CALC`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Calc)
- [`PIVOT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Pivot)
- [`SORT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Sort)