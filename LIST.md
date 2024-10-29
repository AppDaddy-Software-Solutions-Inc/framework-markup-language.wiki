## **&lt;LIST/>** : [**&lt;BOX/>**](./Box)

The &lt;LIST/> widget is used to display a set of of one or more list [&lt;ITEM/>](./ListItem)'s. &lt;LIST/>'s are typically used to display dynamic data (data retrieved from an associated [data source](./Datasource)). 

List's are best for displaying large data sets. List [&lt;ITEM/>](./ListItem)'s lasy loaded, that is, item's are created as they scroll into view and disposed of when they scroll out of view. 

When a &lt;LIST/> is tied to a **datasource**, the first child &lt;ITEM/> is used as a **"prototype"**. For each row returned in the **datasource**, a corresponding &lt;ITEM/> is created from that prototype and its **data** assigned from the row that created it.

## Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| direction | string | vertical | The orientation of the list's items, either "vertical" or "horizontal" | |
| datasource    | string | | The **id** of a valid [data source](./Datasource). Used for **dynamic** [&lt;ITEM/>](./ListItem) creation. | |
| collapsed | bool | false| If set to true creates a collapsed list | |
| selectable | bool | false| If set to true,  [&lt;ITEM/>](./ListItem)'s in the list can be **"selected"** and referenced using the **"selected"** property of the list. <br><br>Note: Individual [&lt;ITEM/>](./ListItem)'s may override this by setting their own **"selectable"** attribute.  | |
| reverse | bool | false| If the list scrolls and builds from bottom up | |

## Properties
| Name            | Values | Default | Description |
|-----------------|--------|---------|-------------|
| selected        |        |         | The data element of the selected [&lt;ITEM/>](./ListItem). This can be used in [data binding](./DataBinding) using {**selected**.*property*} where *property* is the name of the field in the corresponding record |

## Methods
| Name            | Description |
|-----------------|-------------|
| select(*index*)   | Selects the item at the specified *index* |
| deselect(*index*)   | Deselects the item at the specified *index* |
| clear() | deselects any/all selected items |
| insert(*data, index*) | Inserts a new item at the specified *index*. If *index* is not specified, the item is inserted in the first position. New items are created as a copy of the first item using the supplied `data`. The `data` parameter can be either json or xml and is automatically added to the [data source](./Datasource). |
| delete(*index*)       | Deletes the item at the specified *index*, fires the **ondelete** event handler of the item (if specified) and removes the corresponding item from the [data source](./Datasource). |
| move(*indexFrom, indexTo*)      | Moves the item at position *indexFrom* to position *indexTo*. The associated item in the [data source](./Datasource) is also moved |
| forEach(*eventString*)      | Executes the event string defined in *eventString* for each item in the grid. |
| scroll(*pixels*)      | Scrolls the list +/- pixels specified in the direction of the primary axis |
| scrollTo(*id, value*)      | Scrolls the list to the item with the specified *id* and *value* (if supplied). Value can be **"top"**, **"bottom"**, **"start"** or **"end"**. <br> **Note**: Not available with variable size item lists, horizontal lists where the [&lt;ITEM/>](./ListItem) width is set to **width="auto"** or vertical lists where the [&lt;ITEM/>](./ListItem) height is set to **height="auto"**  |

## Examples

###### Example #1 : a simple list of 6000 [&lt;ITEM/>](./ListItem)'s

```xml
<FML  title="LIST (example1)" linkable="true" layout="column">
    <!-- test data -->
    <TESTDATA id="ds1" rows="6000"/>
    
   <BOX margin="20,5,20,5"  borderlabel="Selected Item" radius="5" height="125" pad="15" bordercolor="{THEME.primary}" valign="center" >   
     <TEXT value="Name: {list1.data.first} {list1.data.last} "/>               
     <TEXT value="Occupation: {list1.data.occupation}"/>
  </BOX>
     
    <!-- simple list of 6000 items -->
    <LIST id="list1" data="ds1">
      <ITEM id="item" layout="row" halign="between" valign="center" bordercolor="={this.selected} ? 'green' : {THEME.primary}" borderwidth="={this.selected} ? 3 : 1" radius="5" margin="5,5,5,5" padding="5" selectable="true"> 
          <COL>
          <TEXT value="Row # {data.index}"/>      
          <TEXT value="Name: {data.first} {data.last}"/>
          <TEXT value="Occupation: {data.occupation}"/>
         </COL>          
          <ICON value="check" color="={item.selected} ? 'green' : 'transparent' "/>          
      </ITEM>
    </LIST>
    
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/list-example1.xml)

###### *Example #2 : a simple list with defined items*

```xml
<FML title="LIST (example2)" linkable="true" layout="column" color="{THEME.secondaryContainer}" >
    <COLUMN pad="20" expand="false">
        <TEXT style="h6" value="A dynamic list for when you have a long list of items." />
        <TEXT style="h6" value="Dynamic lists only load items when they are needed on the screen." />
    </COLUMN>
    <LIST>
        <ITEM>
            <BOX color="brown,blur" start="left" end="right" width="100%" height="40%" center="true">
                <TEXT value="Brown" halign="center" />
            </BOX>
        </ITEM>
        <ITEM>
            <BOX color="black,blur" start="left" end="right" width="100%" height="40%" center="true">
                <TEXT value="Black" halign="center" />
            </BOX>
        </ITEM>
        <ITEM>
            <BOX color="bluegrey,blur" start="left" end="right" width="100%" height="40%" center="true">
                <TEXT value="Bluegrey" halign="center" />
            </BOX>
        </ITEM>
        <ITEM>
            <BOX color="grey,blur" start="left" end="right" width="100%" height="40%" center="true">
                <TEXT value="Grey" halign="center" />
            </BOX>
        </ITEM>
        <ITEM>
            <BOX color="white,blur" start="left" end="right" width="100%" height="40%" center="true">
                <TEXT value="White" halign="center" />
            </BOX>
        </ITEM>
    </LIST>
</FML>
```
![Dynamic List](https://fml.dev/images/docs/list.png)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/list-example2.xml)

###### *Example #3 : a collapsed list*
```xml
<?xml version="1.0"?>
<FML title="LIST (example3)" linkable="true">
  <SCROLLER>
    <BOX color="{THEME.primary}" center="true" expand="false" width="100%" pad="20">
      <TEXT style="h6" value="A collapsible list for when you have a short list containing large items"/>
    </BOX>
    <LIST collapsed="true">
      <ITEM>
        <BOX color="yellow" start="left" end="right" width="100%" height="50%" center="true">
          <TEXT value="Yellow" bold="true" size="64"/>
        </BOX>
      </ITEM>
      <ITEM>
        <BOX color="red" width="100%" height="50%" center="true">
          <TEXT value="Red" bold="true" size="64"/>
        </BOX>
      </ITEM>
      <ITEM>
        <BOX color="blue" start="left" end="right" width="100%" height="50%" center="true">
          <TEXT value="Blue" bold="true" size="64"/>
        </BOX>
      </ITEM>
    </LIST>
  </SCROLLER>
</FML>
```
![Collapsed List](https://fml.dev/images/docs/list-collapsed.png)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/list-example3.xml)

### Other Widgets You May Find Useful
- [&lt;ITEM/>](./ListItem)  
- [&lt;GRID/>](./Grid)
- [&lt;TABLE/>](./Table)
- [Data Source](./Datasource)
