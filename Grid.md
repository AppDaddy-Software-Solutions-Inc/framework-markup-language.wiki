## Overview  <!-- omit in toc -->
The [`GRID`](./Grid) is an adaptive layout widget that lists many widgets in both directions regardless of screen size. It is a very consistent widget at the cost of some control over `ROW`/`COLUMN`.

#### Restrictions: 
- The `height` or `width` attribute on `ITEM` is required for the cross-directional axis

- The `GRID` `ITEM`s must be smaller than the minimum screen size

- The direction indicates its forced extent and the cross-axis is its fit extent, so a horizontal direction `GRID` will try and fit items vertically and then force another column of items when there is no more room.

#### Parent: 
Any

#### Children:
[`ITEM`](#Widget-(`ITEM`)-Attributes)

## Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| data | URL | n/a | Data source | |
| scrollshadows | bool | false | Shadows to indicate scrollable | |
| direction | string | "Vertical" | Direction of grid list | |

## Properties
| Name            | Values | Default | Description |
|-----------------|--------|---------|-------------|
| selected        |        |         | The data element of the selected list. This cam be used in binding using the `{selected.xxx}` syntax where `xxx` is the name of the field in the corresponding record |

## Methods
| Name            | Description |
|-----------------|-------------|
| select(index)   | Selects the list item at the specified `index` |
| deselect(index)   | Deselects the list item at the specified `index` |
| clear() | deselects any/all selected items |
| insert(data, index) | Inserts a new item at the specified `index`. If `index` is not specified, the item is inserted in the first position. New items are created as a copy of the first item in the table using the supplied `data`. The `data` parameter can be either json or xml and is automatically added to the `datasource`. |
| delete(index)       | Deletes the item at the specified `index`, fires the `ondelete` handler of the item (if specified) and removes the corresponding item from the `datasource`. |
| move(indexFrom, indexTo)      | Moves the item at position `indexFrom` to position `indexTo`. The associated item in the `datasource` are also moved |
| forEach(eventString)      | Executes the event string for each row in the data model. |
| scroll(pixels)      | Scrolls the list +/- pixels specified in the direction of the primary axis |
| scrollTo(id, value)      | Scrolls the list to the item with the specified id and value (if supplied). Can be 'top', 'bottom', 'start' or 'end'. <br> **Note**: Not available with variable size item lists, horizontal lists where the [`<ITEM/>`](./ListItem) width is set to **width="auto"** or vertical lists where the [`<ITEM/>`](./ListItem) height is set to **height="auto"**  |

## Widget (`ITEM`) Attributes

The `ITEM` is a wrapper for children of grid. When driven from a [Datasources](./Datasources) you can use a single `ITEM` child to be replicated for each return row of data, otherwise each `ITEM` child will be built out individually. `ITEM` has a built in [`BOX`](./Box) with 4px padding all around with a `COLUMN` for its children. 

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| height | int | n/a | Height of each `ITEM`, see [restriction](#Restrictions) |✔|
| width | int | n/a | Width of each `ITEM`, see [restriction](#Restrictions) |✔|
| selected | bool | false | Item is selected | |

## Examples

###### (*fig. a*)
[Datasource Driven Grid](#img-a)
```xml
<GRID data="DB1" scrollshadows="true">
	<ITEM width="200">
		<COLUMN>
			<ROW halign="spacebetween"><BOX><TEXT style="caption" label="{k}"/></BOX><ICON size="22" color="red" icon="flag" /></ROW>
			<ROW halign="center"><TEXT label="{v}"/></ROW>
		</COLUMN>
	</ITEM>
</GRID>
```

###### (*fig. b*) 
[Varying Screen Size Example](#img-c)
```xml
<FML>
    <GRID>
        <ITEM width="200" height="200">
            <BOX width="192" height="192" center="true" elevation="3" radius="6" color="white">
                <TEXT size="48" label="A" />
            </BOX>
        </ITEM>
        <ITEM width="200" height="200">
            <BOX width="192" height="192" center="true" elevation="3" radius="6" color="white">
                <TEXT size="48" label="B" />
            </BOX>
        </ITEM>
        <ITEM width="200" height="200">
            <BOX width="192" height="192" center="true" elevation="3" radius="6" color="white">
                <TEXT size="48" label="C" />
            </BOX>
        </ITEM>
        <ITEM width="200" height="200">
            <BOX width="192" height="192" center="true" elevation="3" radius="6" color="white">
                <TEXT size="48" label="D" />
            </BOX>
        </ITEM>
    </GRID>
</FML>
```

###### (*img. a*)
![GRID w/ Datasource](https://fml.dev/images/docs/GRID-FIGA.png)

###### (*img. b*)
![GRID w/ Datasource](https://fml.dev/images/docs/GRID-FIGB.png)

###### (*img. c*)
![GRID w/ Datasource](https://fml.dev/images/docs/GRID-FIGC.png)


![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/grid-example1.xml)

### Other Widgets You May Find Useful
- [ITEM](./GridItem)
- [Datasources](./Datasources)
- [`ROW`](./Row)
