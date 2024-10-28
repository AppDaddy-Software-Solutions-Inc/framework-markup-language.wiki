## **&lt;GRID/>** : [**&lt;BOX/>**](./Box)

The &lt;GRID/> widget is an adaptive layout widget made up of one or more grid [&lt;ITEM/>](./GridItem)'s. 

A grid can be either **static** or **dynamic**. 

Static grids define all their child [&lt;ITEM/>](Grid-Item)'s. 

Dynamic grids are created by defining a single prototype [&lt;ITEM/>](Grid-Item) and using the **data** attribute to tie it to a valid [**data source**](./DataSource). An [&lt;ITEM/>](Grid-Item) is automatically created for each row in the [**data source**](./DataSource) using the prototype. 

The **height** (for vertically scrolling grids) and **width** (for horizontally scrolling grids) <u>is required</u> on the [&lt;ITEM/>](Grid-Item) and must be smaller than the minimum screen size.


## Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| direction     | string | vertical | Direction of grid list. Values are **"vertical"** or **"horizontal"** | |
| data          | string |  | The **id** of a valid [data source](./Datasource). Used for **dynamic** grid creation. | |
| scrollshadows | bool | false | Show/Hide scroll shadows | |
| allowdrag | bool | false | Show/Hide scroll shadows | |

## Properties
| Name            | Values | Default | Description |
|-----------------|--------|---------|-------------|
| selected        |        |         | The data element of the selected grid. This can be used in binding using the `{selected.xxx}` syntax where `xxx` is the name of the field in the corresponding record |

## Methods
| Name            | Description |
|-----------------|-------------|
| export()   | Exports the grids data to a .csv formatted file |
| select(*index*)   | Selects the item at the specified *index* |
| deselect(*index*)   | Deselects the item at the specified *index* |
| clear() | deselects any/all selected items |
| insert(*data, index*) | Inserts a new item at the specified *index*. If *index* is not specified, the item is inserted in the first position. New items are created as a copy of the first item in the table using the supplied `data`. The `data` parameter can be either json or xml and is automatically added to the [data source](./Datasource). |
| delete(*index*)       | Deletes the item at the specified *index*, fires the **ondelete** event handler of the item (if specified) and removes the corresponding item from the [data source](./Datasource). |
| move(*indexFrom, indexTo*)      | Moves the item at position *indexFrom* to position *indexTo*. The associated item in the [data source](./Datasource) is also moved |
| forEach(*eventString*)      | Executes the event string defined in *eventString* for each item in the grid. |
| scroll(*pixels*)      | Scrolls the list +/- pixels specified in the direction of the primary axis |
| scrollTo(*id, value*)      | Scrolls the list to the item with the specified *id* and *value* (if supplied). Can be 'top', 'bottom', 'start' or 'end'. <br> **Note**: Not available with variable size item lists, horizontal lists where the [`<ITEM/>`](./ListItem) width is set to **width="auto"** or vertical lists where the [`<ITEM/>`](./ListItem) height is set to **height="auto"**  |

## Examples

###### Example #1 : a simple static grid

![img](https://pad.fml.dev/templates/examples/grid-example1.png?x=1)

```xml
<FML>
    <GRID>
        <ITEM id="itm"  width="200" height="200">
            <BOX width="192" height="192" center="true" elevation="3" radius="6" color="={itm.selected} ? 'green' : 'white'">
                <TEXT size="48" label="A" />
            </BOX>
        </ITEM>
        <ITEM id="itm" width="200" height="200">
            <BOX width="192" height="192" center="true" elevation="3" radius="6" color="={itm.selected} ? 'green' : 'white'">
                <TEXT size="48" label="B" />
            </BOX>
        </ITEM>
        <ITEM id="itm" width="200" height="200">
            <BOX width="192" height="192" center="true" elevation="3" radius="6" color="={itm.selected} ? 'green' : 'white'">
                <TEXT size="48" label="C" />
            </BOX>
        </ITEM>
        <ITEM id="itm" width="200" height="200">
            <BOX width="192" height="192" center="true" elevation="3" radius="6" color="={itm.selected} ? 'green' : 'white'">
                <TEXT size="48" label="D" />
            </BOX>
        </ITEM>
        <ITEM id="itm" width="200" height="200">
            <BOX width="192" height="192" center="true" elevation="3" radius="6" color="={itm.selected} ? 'green' : 'white'">
                <TEXT size="48" label="E" />
            </BOX>
        </ITEM>
        <ITEM id="itm" width="200" height="200">
            <BOX width="192" height="192" center="true" elevation="3" radius="6" color="={itm.selected} ? 'green' : 'white'">
                <TEXT size="48" label="F" />
            </BOX>
        </ITEM>
        <ITEM id="itm" width="200" height="200">
            <BOX width="192" height="192" center="true" elevation="3" radius="6" color="={itm.selected} ? 'green' : 'white'">
                <TEXT size="48" label="G" />
            </BOX>
        </ITEM>
        <ITEM id="itm" width="200" height="200">
            <BOX width="192" height="192" center="true" elevation="3" radius="6" color="={itm.selected} ? 'green' : 'white'">
                <TEXT size="48" label="H" />
            </BOX>
        </ITEM>
    </GRID>
</FML>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/grid-example1.xml)

###### Example #2 : a dynamic grid tied to a [data source](./DataSource)

![img](https://pad.fml.dev/templates/examples/grid-example2.png?x=1)

```xml
  <HEADER height="35" color="red" layout="row">    
    <BUTTON id="b1" onclick="b1.type.set('outlined'); b2.type.set('text'); b3.type.set('text'); b4.type.set('text')" label="Home"    type="text" width="150"/>
    <BUTTON id="b2" onclick="b2.type.set('outlined'); b1.type.set('text'); b3.type.set('text'); b4.type.set('text')" label="Camera"  type="text" width="150"/>
    <BUTTON id="b3" onclick="b3.type.set('outlined'); b2.type.set('text'); b1.type.set('text'); b4.type.set('text')" label="Form"    type="text" width="150"/>
    <BUTTON id="b4" onclick="b4.type.set('outlined'); b2.type.set('text'); b3.type.set('text'); b1.type.set('text')" label="Profile" type="text" width="150"/>
  </HEADER>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/grid-example2.xml)

### Other Widgets You May Find Useful
- [**&lt;ITEM/>**](./GridItem)
