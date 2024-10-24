## **&lt;CHECKBOX/>** : [FormField](./FormField)

The &lt;CHECKBOX/> or &lt;CHECK/> widget is a group of one or more checkboxes. Each checkbox in the group is represented by a checkbox [&lt;OPTION/>](./Option). Each checkbox [&lt;OPTION/>](./Option) contains a **value**. The **value** of the &lt;CHECKBOX/> is a list of comma separated **value**s for each [&lt;OPTION/>](./Option) selected.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| data            | string |         | Dynamic option creation based on a [data source](./Datasources) where <b>id</b> is the **id** of the datasource |
| value           | list   |         | A comma separated list of one or more values corresponding to the value of each option |
| size            | int    |  24     | The size in pixels of each checkbox   |
| center          | boolean|  false  | When **true**, the checkboxes are centered within the **layout**   |
| layout          | string | column  | Determines how checkboxs are laid one relative to one another. Values are <b>row</b> or **column**    | 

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

A **&lt;CHECKBOX/>** populated by a [&lt;DATA/>](./Datasources#Data) Datasource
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
