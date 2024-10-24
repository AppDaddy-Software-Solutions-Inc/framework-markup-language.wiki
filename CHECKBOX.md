## **&lt;CHECKBOX/>** : [FormField](./FormField)

The &lt;CHECKBOX/> or &lt;CHECK/> widget is a group of one or more checkboxes. Each checkbox in the group is represented by a single checkbox [&lt;OPTION/>](./Option). 

Each checkbox [&lt;OPTION/>](./Option) contains a single **value**. The **value** of the &lt;CHECKBOX/> itself is a comma separated list of the **value** of each [&lt;OPTION/>](./Option) selected. 

[&lt;OPTION/>](./Option)'s can be defined either statically by placing them inside of the &lt;CHECKBOX/> (*example #1*), or dynamically by creating a single **prototype** [&lt;OPTION/>](./Option) and linking the  checkbox to a [data source](./Datasource) using the checkbox's **data** attribute (*example #3*). 

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| value           | list   |         | A comma separated list of one or more values corresponding to the value of each option (*example #1*) or individual value elements (*example #2*)  |
| size            | int    |  24     | The size in pixels of each checkbox   |
| center          | boolean|  false  | When **true**, the checkboxes are centered within the **layout**   |
| layout          | string | column  | Determines how checkboxs are laid one relative to one another. Values are <b>row</b> or **column**    | 
| wrap            | boolean | false  | Automatically wraps on screen resize    | 
| data            | string |         | Dynamic option creation based on a [data source](./Datasource) where <b>id</b> is the **id** of the datasource |
| startselected   | boolean | false  | Used with dynamic option creation via the **data** attribute. If **true** options created from the prototype will automatically be selected.   | 

## Methods
| Name            | Description |
|-----------------|-------------|
| check           | checks all options in the checkbox control |
| uncheck         | unchecks all options in the checkbox control |
| toggle          | toggles check <-> unchecked |

## Examples

###### Example #1 : static checkbox with 4 options with checkbox value set to a,c using the value property

```xml
<COL valign="center" halign="between">
    <CHECKBOX id="checkboxinput" size="65" value="a,c">
        <OPTION value="a" label="A"/>
        <OPTION value="b" label="B"/>
        <OPTION value="c" label="C"/>
        <OPTION value="d" label="D"/>
    </CHECKBOX>
    <TEXT value="Checkbox: {checkboxinput}" />
</COL>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/checkbox-example1.xml)

###### Example #2 : static checkbox with 4 options with the checkbox value set to a,c using elements

```xml
<COL valign="center" halign="between">
    <CHECKBOX id="checkboxinput" size="65">
        <value>a</value> 
	<value>c</value> 
        <OPTION value="a" label="A"/>
        <OPTION value="b" label="B"/>
        <OPTION value="c" label="C"/>
        <OPTION value="d" label="D"/>
    </CHECKBOX>
    <TEXT value="Checkbox: {checkboxinput}" />
</COL>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/checkbox-example2.xml)

###### Example #3 : static checkbox with 4 options with checkbox value set to a,c using the option selected property

```xml
<COL valign="center" halign="between">
    <CHECKBOX id="checkboxinput" size="65">
        <OPTION value="a" label="A" selected="true"/>
        <OPTION value="b" label="B"/>
        <OPTION value="c" label="C" selected="true"/>
        <OPTION value="d" label="D"/>
    </CHECKBOX>
    <TEXT value="Checkbox: {checkboxinput}" />
</COL>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/checkbox-example2.xml)


###### Example #2 : dynamic checkbox based on a [data source](./DataSource)

```xml
<FML>
    <COL center="true">
        <CHECKBOX id="monthcheckbox" data="MONTHS">
            <value>January</value>     
            <value>March</value>     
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
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/checkbox-example3.xml)

## Other Widgets You May Find Useful:
- [Data Source](./Datasource)
- [&lt;FORM/>](./Form)
- [&lt;RADIO/>](./Radio)
- [&lt;SELECT/>](./Select)
