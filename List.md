## LIST : [ViewableWidget](./ViewableWidget)

The **&lt;LIST/>** widget is used to display a set of of one or more [**&lt;ITEM/>**](./ListItem)'s. **&lt;LIST/>**'s are typically used to display dynamic data (data retrieved from a **[datasource](./Datasources)**). 

Unlike [**&lt;ROW/>**](./Row) or [**&lt;COLUMN/>**](./Column) widgets, a **&lt;LIST/>** can have a fixed size (width and/or height) and its child **&lt;ITEM/>**'s scroll into view within those dimensions. 

List are also more efficient for rendering large data sets. FML widgets are created as they scroll into view (lazy loaded).

When a **&lt;LIST/>** is tied to a **datasource**, the first child **&lt;ITEM/>** is used as a **"prototype"**. For each row returned in the **datasource**, a corresponding **&lt;ITEM/>** is created from that prototype and its **data** assigned from the row that created it.

## Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| data     | string | | The id of the associated [**datasource**](./Datasources) (if data driven). | |
| collapsed | bool | false| If set to true creates a collapsed list | |
| selectable | bool | false| If set to true,  [**&lt;ITEM/>**](./ListItem)'s in th elist can be **"selected"** and referenced using the "selected" property of the list. | |
| reverse | bool | false| if the list scrolls and builds from bottom up | |
| direction | string ("vertical", "horizontal") | "vertical" | The orientation of the list's items | |



## Examples

###### *Example #1 : a simple list*

```xml
<FML>
    <!-- test data -->
    <TESTDATA id="ds1" rows="6000"/>

    <!-- simple list of 6000 items -->
    <LIST data="ds1">
      <ITEM layout="column" bordercolor="{THEME.primary}" radius="5" margin="5,0,0,0" padding="5"> 
          <TEXT value="Row # {data.index}"/>      
          <TEXT value="Name: {data.first} {data.last}"/>
          <TEXT value="Occupation: {data.occupation}"/>
      </ITEM>
    </LIST>
    
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/list-example1.xml)

###### *Example #2 : a simple list with defined items*

```xml
<FML>
    <COLUMN>
        <BOX color="#B7D1DA" expand="false" width="100%">
            <CENTER>
                <PADDING all="20">
                    <TEXT style="h6" value="A dynamic list for when you have a long list of items." />
                    <TEXT style="h6" value="Dynamic lists only load items when they are needed on the screen." />
                </PADDING>
            </CENTER>
        </BOX>
        <EXPANDED>
            <BOX>
                <LIST collapsed="false">
                    <ITEM>
                        <BOX color="brown,blur" start="left" end="right" width="100%" height="20%" center="true">
                            <TEXT value="Brown"/>
                        </BOX>
                    </ITEM>
                    <ITEM>
                        <BOX color="black,blur" start="left" end="right" width="100%" height="20%" center="true">
                            <TEXT value="Black"/>
                        </BOX>
                    </ITEM>
                    <ITEM>
                        <BOX color="bluegrey,blur" start="left" end="right" width="100%" height="20%" center="true">
                            <TEXT value="Bluegrey"/>
                        </BOX>
                    </ITEM>
                    <ITEM>
                        <BOX color="grey,blur" start="left" end="right" width="100%" height="20%" center="true">
                            <TEXT value="Grey"/>
                        </BOX>
                    </ITEM>
                    <ITEM>
                        <BOX color="white,blur" start="left" end="right" width="100%" height="20%" center="true">
                            <TEXT value="White"/>
                        </BOX>
                    </ITEM>
                </LIST>
            </BOX>
        </EXPANDED>
    </COLUMN>
</FML>
```
![Dynamic List](https://fml.dev/images/docs/list.png)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/list-example22.xml)

###### *Example #3 : a collapsed list*
```xml
<FML>
    <COLUMN>
        <BOX color="#B7D1DA" center="true" expand="false" width="100%">
            <PADDING all="20">
                <TEXT style="h6" value="A collapsible list for when you have a short list containing large items" />
            </PADDING> 
        </BOX>
        <EXPANDED>
            <LIST collapsed="true">
                <ITEM>
                    <BOX color="yellow" start="left" end="right" width="100%" height="50%" center="true">
                        <TEXT value="Yellow" bold="true" size="64" />
                    </BOX>
                </ITEM>
                <ITEM>
                    <BOX color="red" width="100%" height="50%" center="true">
                        <TEXT value="Red" bold="true" size="64" />
                    </BOX>
                </ITEM>
                <ITEM>
                    <BOX color="blue" start="left" end="right" width="100%" height="50%" center="true">
                        <TEXT value="Blue" bold="true" size="64" />
                    </BOX>
                </ITEM>
            </LIST>
        </EXPANDED>
    </COLUMN>
</FML>
```
![Collapsed List](https://fml.dev/images/docs/list-collapsed.png)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/list-example3.xml)

### Other Widgets You May Find Useful
- [Datasources](./Datasources)
- [`ITEM`](./LISTITEM)  
- [`COLUMN`](./COLUMN)  
- [`ROW`](./Row)
- [`SCROLLER`](./Scroller)  

