## Overview  <!-- omit in toc -->
The [`BARCODE`](./Filter) Datasource is a custom URL that returns barcode data that is read on the device. It can be accessed by using the url="barcode:\\\\LocalHost?" from one of the [Datasources](./Datasources), and triggered by using the fire('ID') event.

#### Table of Contents <!-- omit in toc -->
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Bindings](#bindings)
- [Examples](#examples)
  - [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`BARCODE`](./Filter) Datasource is used to read, access, and display barcode data within a template. It uses the same `Properties` as [`Datasource`].

#### Ideals:
 - To read a BARCODE and access and/or send its data from a mobile device.

#### Restrictions: 
 - BARCODE only works on mobile.

## Bindings

| Name    | Type    |  Description  | 
|---------|---------|:-------------:|
| barcode | string  | The value of the barcode.  |
| format  | string  | The format of the barcode being scanned. |
| display | string  | The display characters of the barcode. |

## Examples

```xml
<Datasource id="BARCODE" url="barcode://localhost"/>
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
- [Datasources](./Datasources)
- [`CALC`](./Calc)
- [`PIVOT`](./Pivot)
- [`SORT`](./Sort)