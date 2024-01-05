## Overview

The [`RADIO`](./Radio) widget creates a list of [`OPTION`](./Option) widgets with an interactive radio selector. Only one radio `OPTION` can be selected for the `RADIO`.

#### Restrictions:
- For multiple selections use the [`SELECT`](./Select) widget.
- A user can only select one `OPTION` within the `RADIO` at a time.

## Attributes :: [FormField](./FormField) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| data        | string   | null   | The Datasource to populate the `OPTION`s with. See [Datasources](./Datasources). |
| value        | string | null | The initial value that the widget will mark as selected, can be a list separated by commas. |
| width        | int / %   | null   | The width of the widget. |
| size        | int   | null   | The size of the [`RADIO`] icon. |
| color        | string   | null   | The color of the checkbox icon |
| onchange | string | n/a | declares events to be called on change | |
| layout | string | column | Orientation to layout the options, alternatively it can be set to row | |

## Examples

![Radio](https://fml.dev/images/docs/radio.png)
```xml
<RADIO id="radio" size="30" value="#0000FF">
    <OPTION value="#FF0000" label="Red"/>
    <OPTION value="#0000FF" label="Blue"/>
    <OPTION value="#00FF00" label="Green"/>
    <OPTION value="#000000" label="Black"/>
</RADIO>
```


A `RADIO` populated by a [`DATA`](./Datasources#Data) Datasource
```xml
<FML>
    <COL center="true">
        <RADIO id="monthradio" data="MONTHS" size="30">
            <OPTION value="{data.month}" label="{data.month}"/>
        </RADIO>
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

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/radio-example1.xml)

## Other Widgets You May Find Useful:
- [Checkbox](./Checkbox)
- [Select](./Select)
- [Form](./Form)
- [Datasources](./Datasources)