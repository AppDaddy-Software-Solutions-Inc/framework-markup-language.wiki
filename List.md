# List Widget <!-- omit in toc -->

### Overview
The `LIST` widget displays an ordered column of widgets that is more efficient at building and displaying items but offers less versatility than a [`COLUMN`](./Column). A `LIST` can be built from a single `ITEM` with a [Datasource](./Datasources) on the `LIST` or a `LIST` with multiple `ITEM` children created manually within the template, see [example](#Model).

##### Table of Contents <!-- omit in toc -->
- [Attributes :: VisibleWidget (inherited attributes)](#attributes--visiblewidget-inherited-attributes)
  - [Usage:](#usage)
    - [Ideals:](#ideals)
    - [Restrictions and Caveats](#restrictions-and-caveats)
      - [Child(ren):](#children)
  - [Examples](#examples)
        - [List](#list)
        - [Collapsed List](#collapsed-list)
  - [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Attributes :: [VisibleWidget](./VisibleWidget) (inherited attributes)
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| data     | string | n/a| The id of the [DATASOURCE](./Datasources) if the list is derrived from an external source | |
| collapsed | bool | false| If set to true creates a collapsed list | |
| selectable | bool | false| If set to true, the list is selectable much like | |
| reverse | bool | false| if the list scrolls and builds from bottom up | |
| direction | string | 'vertical' | The direction of the list, 'vertical' or 'horizontal'. | |


### Usage:
List provides a simple way to layout multiple items, collapsed lists will minimize the screen space lists take up on a page and let the user decide what it relevant to them to see while uncollapsed lists will display a full list that loads items as the user scrolls reducing resource usage.

#### Ideals:
- A `collapsed=false` `LIST` is best used long lists of items as it will dynamically load the items as the user scrolls
- A `collapsed=true` `LIST` is best for items that are large that you want to take up less space

#### Restrictions and Caveats 
- A `LIST` is built solely out of [`ITEM`](./Box) wrapper children. The `ITEM` is simly a [`BOX`](./Box) by another name

##### Child(ren):
- [`ITEM`](./Box)  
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

