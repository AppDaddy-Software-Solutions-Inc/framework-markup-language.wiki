## Overview

The [`CHECKBOX`](./Checkbox) widget creates a list of [`OPTION`](./Option) widgets with one or more checkable boxes. The `CHECKBOX` returns its value(s) as a list.

#### Restrictions:
- If a user is intended to select no more than a single option use a [`RADIO`](./Radio) or the [`SELECT`](./Select) widget

#### Children:
`OPTION` which takes a `value` and a `label` see the [Example](#examples) for use.

## Attributes :: [FormField](./FormField) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| data            | string  |        | The datasource id for building options dynamically from data. See [Datasources](./Datasources). |
| value           | List    |        | A single or comma seperated list of values |
| width           | int / % | null   | The width of the widgets text field. |
| layout          | string  | column | Ceckbox optio layout. "row" or "column" (default)| |

## Events
| Name            | Description |
|-----------------|-------------|
| onchange        | fires the semi-colon seperated list of events |

## Methods
| Name            | Description |
|-----------------|-------------|
| check           | checks all options in the checkbox control |
| uncheck         | unchecks all options in the checkbox control |
| toggle          | toggles check <-> unchecked |

## Examples

![Checkbox](https://fml.dev/images/docs/checkbox.png)

```xml
<COL valign="center" halign="between">
    <CHECKBOX id="checkboxinput">
        <OPTION value="a" label="A"/>
        <OPTION value="b" label="B"/>
        <OPTION value="c" label="C"/>
        <OPTION value="d" label="D"/>
    </CHECKBOX>
    <TEXT value="Checkbox: {checkboxinput}" />
</COL>
```

A `CHECKBOX` populated by a [`DATA`](./Datasources#Data) Datasource
```xml
<FML>
    <COL center="true">
        <CHECKBOX id="monthcheckbox" data="MONTHS">
            <OPTION value="{data.month}" label="{data.month}"/>
        </CHECKBOX>
	</COL>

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

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/checkbox-example1.xml)

---

## Other Widgets You May Find Useful:
- [RADIO](./Radio)
- [SELECT](./Select)
- [FORM](./Form)
- [Datasources](./Datasources)
