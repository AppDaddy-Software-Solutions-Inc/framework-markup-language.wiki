## Overview  <!-- omit in toc -->
The [`FILTER`](./Filter) is a child of [Datasources](./Datasources) that filters the data returned by removing rows that do not match the `filter` attribute specifications. The [`FILTER`](./Filter) is useful for removing data from a [Datasource](./Datasources) that is not relevant or would be a hinderance to the widget you are supplying the data to.

#### Restrictions: 
> The filter can only filter fields in the data using boolean eval expressions with comparison operators

#### Parent: 
[Datasources](./Datasources)

#### Children:
None

## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| filter | eval string | "" | boolean expression to evaluate and filter against | ✔ |
| enabled | bool | "true" | boolean expression to (en/dis)able filter | ✔ |

## Examples
This example shows how to filter on a datasource 

```xml
<FML>  
	<!-- We used a DATA datasource but any datasource can be used 
	Filter can be applied to the original data source or to a subset 
	DATA datasource as we have done here -->
    <DATA id="People" root="SET.ROW">
        <VALUE>
            <![CDATA[
            <SET>
                <ROW>
                    <NAME>Avery Alberton</NAME>
                    <COUNTRY>United States</COUNTRY>
                    <CITY>Chicago</CITY>
                </ROW>
                <ROW>
                    <NAME>Ben Bordeau</NAME>
                    <COUNTRY>Canada</COUNTRY>
                    <CITY>Kingston</CITY>
                </ROW>
                <ROW>
                    <NAME>Davey Downie</NAME>
                    <COUNTRY>United States</COUNTRY>
                    <CITY>Rochester</CITY>
                </ROW>
                <ROW>
                    <NAME>Jim Jaimison</NAME>
                    <COUNTRY>Canada</COUNTRY>
                    <CITY>Ottawa</CITY>
                </ROW>
                <ROW>
                    <NAME>Samantha Smith</NAME>
                    <COUNTRY>Canada</COUNTRY>
                    <CITY>Kingston</CITY>
                </ROW>
                <ROW>
                    <NAME>Orville Richard Burrell</NAME>
                    <COUNTRY>Jamaica</COUNTRY>
                    <CITY>Kingston</CITY>
                </ROW>
            </SET>
            ]]>
        </VALUE>
        
        <DATA id="Canadians">
            <FILTER filter="={data.COUNTRY} == 'Canada'" />
        </DATA>
        
        <DATA id="Kingstonians">
            <FILTER filter="={data.CITY} == 'Kingston'" />
        </DATA>

        <DATA id="KingstonCA">
            <FILTER filter="={data.COUNTRY} == 'Canada' &amp;&amp; {data.CITY} == 'Kingston'" />
        </DATA>
    </DATA>

    <CENTER>
        <TEXT value="Canadians" />
        <SELECT id="sel1" data="Canadians">
            <OPTION value="{data.NAME}" />
        </SELECT>
        <PAD top="10" />
        
        <TEXT value="Kingstonians" />
        <SELECT id="sel2" data="Kingstonians">
            <OPTION value="{data.NAME}" />
        </SELECT>
        <PAD top="10" />

        <TEXT value="Canadian Kingstonians" />
        <SELECT id="sel3" data="KingstonCA">
            <OPTION value="{data.NAME}" />
        </SELECT>
    </CENTER>
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/icons-example1.xml)


### Other Widgets You May Find Useful
- [Datasources](./Datasources)
- [`CALC`](./Calc)
- [`PIVOT`](./Pivot)
- [`SORT`](./Sort)
