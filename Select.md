## Overview

The [`SELECT`](./Select) widget creates a dropdown that can contain hardcoded [`OPTION`](./Option) values. 

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*fig. b*)](#fig-b)
        - [(*img. b*)](#img-b)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
Allows a user to select from a list of values, this list can be searchable with `typeahead=true` and can take custom values if `inputenabled=true` too. The selection values can be hardcoded `OPTION`s ([fig-a](#fig-a)) or populated by a Datasource ([fig-b](#fig-b))

#### Ideals:
- Selection of one specified value.

#### Restrictions:
- If populating the `SELECT` from a Datasource using `data=` ensure to have exactly one `OPTION` child with bindings matching the data.

## Attributes :: [FormField](./FormField) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| data | string   | null     | The Datasource that populates the `OPTION` | |
| width    | int   | null     | The width of the select. The default is the size of the largest `OPTION` child | |
| onchange   | string   | null     | The EVENT string to be executed when the SELECT is changed. | |
| inputenabled    | bool   | false     | Only works if `typeahead=true`,he select will act like an input and accept non option values. | |
| addempty  | bool   | true     | Adds an empty value at the start of the list provided from a Datasource |
| editable    | bool   | true     | Can the user change the value of the select. | |
| enabled   | bool   | true     | If the user can interact with the select. | |

## Examples
###### (*fig. a*)
A `SELECT` populated with hardcoded `OPTION`s
```xml
<FML>
    <ROW center="true">
        <SELECT id="pineappleonpizza">
            <OPTION value="true" label="Yes"/>
            <OPTION value="false" label="No"/>
        </SELECT>
	</ROW>
</FML>
```
###### (*fig. b*)
A `SELECT` populated by [`DATA`](./Datasources#Data) Datasource that is searchable
```xml
<FML>
    <ROW center="true">
        <SELECT id="monthselector" data="MONTHS" typeahead="true">
            <OPTION value="{data.month}" label="{data.month}"/>
        </SELECT>
	</ROW>

	<DATA id="MONTHS" root="ROWS.ROW">
        <VALUE>
            <![CDATA[<ROWS>
                <ROW>
                    <month>January</month>
                </ROW>
                <ROW>
                    <month>February</month>
                </ROW>
                <ROW>
                    <month>March</month>
                </ROW>
                <ROW>
                    <month>April</month>
                </ROW>
                <ROW>
                    <month>May</month>
                </ROW>
                <ROW>
                    <month>June</month>
                </ROW>
                <ROW>
                    <month>July</month>
                </ROW>
                <ROW>
                    <month>August</month>
                </ROW>
                <ROW>
                    <month>September</month>
                </ROW>
                <ROW>
                    <month>October</month>
                </ROW>
                <ROW>
                    <month>November</month>
                </ROW>
                <ROW>
                    <month>December</month>
                </ROW>
            </ROWS>]]>
        </VALUE>
    </DATA>
</FML>
```
###### (*img. b*)
![Example](https://fml.dev/assets/images/docs/select.png)


![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/select-example1.xml&amp;title=Select&nbsp;Example1)

## Other Widgets You May Find Useful:
- [`FORM`](./Form)
- [`INPUT`](./Input)
- [`CHECKBOX`](./Checkbox)
- [`RADIO`](./Radio)
- [Datasources](./Datasources)

