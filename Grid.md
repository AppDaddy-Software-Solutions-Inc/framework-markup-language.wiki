## Overview  <!-- omit in toc -->
The [`GRID`](./Grid) is an adaptive layout widget that lists many widgets in both directions regardless of screen size. It is a very consistent widget at the cost of some control over `ROW`/`COLUMN`.  

#### Table of Contents <!-- omit in toc -->
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
    - [Parent:](#parent)
    - [Children:](#children)
- [Widget (`GRID`) Attributes](#widget-grid-attributes)
- [Widget (`ITEM`) Attributes](#widget-item-attributes)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*fig. b*)](#fig-b)
        - [(*img. a*)](#img-a)
        - [(*img. b*)](#img-b)
        - [(*img. c*)](#img-c)
  - [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`GRID`](./Grid) is the best layout widget to display a lot of widgets in varying/changing screen sizes. It can take in a Datasource and replicate the child `ITEM` for each data row the broker returns. `GRID` will automatically create more vertical space with a scroller if the combined height of the items is larger than the available height.

#### Ideals:
- `GRID` should be used for laying out 7+ items on a trivial screen size, otherwise consider one or both of a Row/Column
- `ITEM` children should be similarly sized to ensure visual consistency

#### Restrictions: 
- The `height` or `width` attribute on `ITEM` is required for the cross-directional axis

- The `GRID` `ITEM`s must be smaller than the minimum screen size

- The direction indicates its forced extent and the cross-axis is its fit extent, so a horizontal direction `GRID` will try and fit items vertically and then force another column of items when there is no more room.

#### Parent: 
Any

#### Children:
[`ITEM`](#Widget-(`ITEM`)-Attributes)

## Widget (`GRID`) Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| data | URL | n/a | Data source | |
| scrollshadows | bool | false | Shadows to indicate scrollable | |
| direction | string | "Vertical" | Direction of grid list | |

## Widget (`ITEM`) Attributes

The `ITEM` is a wrapper for children of grid. When driven from a [Datasources](./Datasources) you can use a single `ITEM` child to be replicated for each return row of data, otherwise each `ITEM` child will be built out individually. `ITEM` has a built in [`BOX`](./Box) with 4px padding all around with a `COLUMN` for its children. 

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| height | int | n/a | Height of each `ITEM`, see [restriction](#Restrictions) |✔|
| width | int | n/a | Width of each `ITEM`, see [restriction](#Restrictions) |✔|

## Examples

###### (*fig. a*)
[Datasource Driven Grid](#img-a)
```xml
<GRID Datasource="DB1" scrollshadows="true">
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
![GRID w/ Datasource](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/GRID-FIGA.png)

###### (*img. b*)
![GRID w/ Datasource](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/GRID-FIGB.png)

###### (*img. c*)
![GRID w/ Datasource](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/GRID-FIGC.png)


![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/grid-example1.xml?title=Grid&nbsp;Example1)

### Other Widgets You May Find Useful
- [Datasources](./Datasources)
- [`BUTTON`](./Button)  
- [`BOX`](./Box)
- [`COLUMN`](./Column)  
- [`ROW`](./Row)
