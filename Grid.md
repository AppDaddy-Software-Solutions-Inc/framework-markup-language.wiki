## Overview  <!-- omit in toc -->
The [`GRID`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Grid) is an adaptive layout widget that lists many widgets in both directions regardless of screen size. It is a very consistent widget at the cost of some control over `ROW`/`COLUMN`.  

#### Table Of Contents  <!-- omit in toc -->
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
The [`GRID`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Toolbar) is the best layout widget to display a lot of widgets in varying/changing screen sizes. It can take in a databroker and replicate the child `ITEM` for each data row the broker returns.

#### Ideals:
 - `GRID` should be used for laying out 7+ items on a trivial screen size, otherwise consider one or both of a Row/Column
 - `ITEM` children should be similarly sized to ensure visual consistency

#### Restrictions: 
> The `height` or `width` attribute on `ITEM` is required for the cross-directional axis

> The `GRID` `ITEM`s must be smaller than the minimum screen size

> The direction indicates its forced extent and the cross-axis is its fit extent, so a horizontal direction `GRID` will try and fit items vertically and then force another column of items when there is no more room.

#### Parent: 
Any

#### Children:
[`ITEM`](#Widget-(`ITEM`)-Attributes)

## Widget (`GRID`) Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| databroker | URL | n/a | Data source | |
| scrollshadows | Bool | false | Shadows to indicate scrollable | |
| direction | String | "Vertical" | Direction of grid list | |

## Widget (`ITEM`) Attributes

The `ITEM` is a wrapper for children of grid. When driven from a [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker) you can use a single `ITEM` child to be replicated for each return row of data, otherwise each `ITEM` child will be built out individually. `ITEM` has a built in [`CARD`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Card) with 4px padding all around with a `COLUMN` for its children. 

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| height | Int | n/a | Height of each `ITEM`, see [restriction](#Restrictions) |✔|
| width | Int | n/a | Width of each `ITEM`, see [restriction](#Restrictions) |✔|

## Examples

###### (*fig. a*)
[Databroker Driven Grid](#img-a)
```xml
<GRID databroker="DB1" scrollshadows="true">
	<ITEM width="200">
		<COLUMN>
			<ROW halign="spacebetween"><CARD><TEXT style="caption" label="{k}"/></CARD><ICON size="22" color="red" icon="flag" /></ROW>
			<ROW halign="center"><TEXT label="{v}"/></ROW>
		</COLUMN>
	</ITEM>
</GRID>
```

###### (*fig. b*) 
[Varying Screen Size Example](#img-c)
```xml
<GRID>
	<ITEM width="200" height="200"><SHAPE width="192" height="192"><CENTER><TEXT size="48" label="A" /></CENTER></SHAPE></ITEM>
	<ITEM width="200" height="200"><SHAPE width="192" height="192"><CENTER><TEXT size="48" label="B" /></CENTER></SHAPE></ITEM>
	<ITEM width="200" height="200"><SHAPE width="192" height="192"><CENTER><TEXT size="48" label="C" /></CENTER></SHAPE></ITEM>
	<ITEM width="200" height="200"><SHAPE width="192" height="192"><CENTER><TEXT size="48" label="D" /></CENTER></SHAPE></ITEM>
</GRID>
```

###### (*img. a*)
![GRID w/ Databroker](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/GRID-FIGA.png)

###### (*img. b*)
![GRID w/ Databroker](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/GRID-FIGB.png)

###### (*img. c*)
![GRID w/ Databroker](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/GRID-FIGC.png)

### Other Widgets You May Find Useful
- [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker)
- [`BUTTON`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Button)  
- [`CARD`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Card)
- [`COLUMN`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Column)  
- [`ROW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row)
