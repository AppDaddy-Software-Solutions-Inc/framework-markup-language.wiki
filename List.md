# List Widget <!-- omit in toc -->

### Overview
The `LIST` widget displays an ordered column of widgets that is more efficient at building and displaying items but offers less versatility than a [`COLUMN`](./Column). A `LIST` can be built from a single `ITEM` with a [Datasource](./Datasources) on the `LIST` or a `LIST` with multiple `ITEM` children created manually within the template, see [example](#Model).

##### Table of Contents <!-- omit in toc -->
- [Overview](#overview)
- [Attributes](#attributes)
- [Usage:](#usage)
	- [Ideals:](#ideals)
	- [Restrictions and Caveats](#restrictions-and-caveats)
		- [Child(ren):](#children)
- [Examples](#examples)
			- [List](#list)
			- [Collapsed List](#collapsed-list)
- [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

### Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| data | string | n/a| Iterates the `ITEM` for each datarow | |
| collapsed | bool | false| If set to true creates a collapsed list | |


### Usage:
List provides a simple way to layout multiple items, collapsed lists will minimize the screen space lists take up on a page and let the user decide what it relevant to them to see while uncollapsed lists will display a full list that loads items as the user scrolls reducing resource usage.

#### Ideals:
- A `collapsed=false` `LIST` is best used long lists of items as it will dynamically load the items as the user scrolls
- A `collapsed=true` `LIST` is best for items that are large that you want to take up less space

#### Restrictions and Caveats 
- A `LIST` is built solely out of `ITEM` wrapper children

##### Child(ren):
- `ITEM`
### Examples
###### List
```xml
<T>
    <COLUMN>
        <CONTAINER color="#B7D1DA" expand="false" width="100%">
            <CENTER>
                <PADDING all="20">
                    <TEXT style="h6" value="A dynamic list for when you have a long list of items." />
                    <TEXT style="h6" value="Dynamic lists only load items when they are needed on the screen." />
                </PADDING>
            </CENTER>
        </CONTAINER>
        <EXPANDED>
            <CONTAINER>
                <LIST collapsed="false">
                    <ITEM>
                        <CONTAINER color="brown,blur" start="left" end="right" width="100%" height="20%" center="true">
                            <TEXT value="Brown"/>
                        </CONTAINER>
                    </ITEM>
                    <ITEM>
                        <CONTAINER color="black,blur" start="left" end="right" width="100%" height="20%" center="true">
                            <TEXT value="Black"/>
                        </CONTAINER>
                    </ITEM>
                    <ITEM>
                        <CONTAINER color="bluegrey,blur" start="left" end="right" width="100%" height="20%" center="true">
                            <TEXT value="Bluegrey"/>
                        </CONTAINER>
                    </ITEM>
                    <ITEM>
                        <CONTAINER color="grey,blur" start="left" end="right" width="100%" height="20%" center="true">
                            <TEXT value="Grey"/>
                        </CONTAINER>
                    </ITEM>
                    <ITEM>
                        <CONTAINER color="white,blur" start="left" end="right" width="100%" height="20%" center="true">
                            <TEXT value="White"/>
                        </CONTAINER>
                    </ITEM>
                </LIST>
            </CONTAINER>
        </EXPANDED>
    </COLUMN>
</T>
```
![Dynamic List](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/list.png)

###### Collapsed List
```xml
<T>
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
</T>
```
![Collapsed List](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/list-collapsed.png)

### Other Widgets You May Find Useful
- [Datasources](./Datasources)
- [`COLUMN`](./COLUMN)  
- [`ROW`](./Row)
- [`SCROLLER`](./Scroller)  

