## BLOB : [VARIABLE](./Variable)

The **&lt;BLOB/>** widget holds a value. Unlike **&lt;VAR/>**, the **&lt;BLOB/>** widget does not decode binding strings. This is helpful when the developer wishes to store strings that may contain {} syntax.

## Examples

###### (*Example 1*)

```xml
<FML title="VAR (example1)" linkable="true">

    <VAR id="tab" value="" onchange="count.set({count} + 1)" />
    <VAR id="count" value="0" />

    <BOX center="true">
        <BOX layout="row" expand="false"  halign="between" color="{THEME.onprimary}" radius="20">
            <BTN type="={tab} == 1 ? elevated : outlined" label="Tab 1" onclick="tab.set(1)" />
            <BTN type="={tab} == 2 ? elevated : outlined" label="Tab 2" onclick="tab.set(2)" />
            <BTN type="={tab} == 3 ? elevated : outlined" label="Tab 3" onclick="tab.set(3)" />
        </BOX>
        <BOX width="200" height="100" center="true">
            <TEXT visible="=!noe({tab})" value="Selected Tab: **{tab}**" />
            <TEXT visible="=!noe({tab})" value="Swapped Tabs: **{count}**" />
        </BOX>
    </BOX>

</FML>

```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/stack-example2.xml)

## Other Widgets You May Find Useful:
- [`VARIABLE`](./Variable)
- [`INTEGER`](./Integer)
- [`DOUBLE`](./Double)
- [`BOOLEAN`](./Boolean)
- [`CONSTANT`](./Constant)
- [`Databinding`](./Databinding-Basics)
- [`Events`](./Event)

