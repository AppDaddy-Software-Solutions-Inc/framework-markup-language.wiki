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
- If given a hard list of OPTIONS not from a datasource, ensure you have value="" set on the select to the starting value you prefer.
## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id    | string   | null     | The id of the widget used for databinding. | |
| value   | string   | null     | The value of the Select on startup. Must be set to an existing option when not populating options from a datasource. |
| defaultvalue   | string   | null     | The value of the SELECT if no value is entered upon posting. | |
| data | string   | null     | The Datasource that populates the `OPTION` | |
| width    | int   | null     | The width of the select. The default is the size of the largest `OPTION` child | |
| onchange   | string   | null     | The EVENT string to be executed when the SELECT is changed. | |
| post   | bool   | null     | If the document will post. True will post even when visibility is false, false will never post, null will post when visible. | |
| typeahead  | bool   | null     | If the `SELECT` is searchable by typing | |
| inputenabled    | bool   | false     | Only works if `typeahead=true`,he select will act like an input and accept non option values. | |
| addempty  | bool   | true     | Adds an empty value at the start of the list provided from a Datasource |
| editable    | bool   | true     | Can the user change the value of the select. | |
| enabled   | bool   | true     | If the user can interact with the select. | |
| mandatory   | bool  | false     | If true  `FORM`s will alarm you if this value is empty and prevent submission. | |
| visible   | bool  | true     | The visibility of the widget, if this is false the form will not submit the value unless `post` is set to true. | |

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


![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/select-example1.xml?title=Select&nbsp;Example1)

## Other Widgets You May Find Useful:
- [`FORM`](./Form)
- [`INPUT`](./Input)
- [`CHECKBOX`](./Checkbox)
- [`RADIO`](./Radio)
- [Datasources](./Datasources)

