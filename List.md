## LIST : [ViewableWidget](./ViewableWidget)

The **&lt;LIST/>** widget is used to display an ordered list of of one or more widgets. **&lt;LIST/>**'s are typically used to display dynamic data (data retrieved from a **[Datasource](./Datasources)**) or a list of several items. Unlike [**&lt;ROW/>**](./Row) or [**&lt;COLUMN/>**](./Column), a **&lt;LIST/>** can have a fixed size (width and/or height) and its child **&lt;ITEM/>** widgets are lazy loiaded and scrolled in and out of view within the list. A **&lt;LIST/>** can be built from a single `ITEM` with a [Datasource](./Datasources) on the **&lt;LIST/>** or a `LIST` with multiple `ITEM` children created manually within the template, see [example](#Model).

#### Restrictions and Caveats 
- A `LIST` is built solely out of [`ITEM`](./Item) wrapper children. The `ITEM` is simly a [`BOX`](./Box) by another name

## Attributes :: [VisibleWidget](./VisibleWidget) (inherited attributes)
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| data     | string | n/a| The id of the [DATASOURCE](./Datasources) if the list is derrived from an external source | |
| collapsed | bool | false| If set to true creates a collapsed list | |
| selectable | bool | false| If set to true, the list is selectable much like | |
| reverse | bool | false| if the list scrolls and builds from bottom up | |
| direction | string | 'vertical' | The direction of the list, 'vertical' or 'horizontal'. | |



### Examples
###### List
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

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/list-example1.xml)

###### Collapsed List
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

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/list-example2.xml)

### Other Widgets You May Find Useful
- [Datasources](./Datasources)
- [`ITEM`](./LISTITEM)  
- [`COLUMN`](./COLUMN)  
- [`ROW`](./Row)
- [`SCROLLER`](./Scroller)  

