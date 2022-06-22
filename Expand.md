## Overview  <!-- omit in toc -->
[`EXPANDED`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Expanded) is really useful for creating dynamic [`ROW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row) or [`COLUMN`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Column) widgets which have variable sized children expanding them to a uniform size, which allows you to create really consistent and reuseable layouts regardless of varying children widgets. 

#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
		- [Parent:](#parent)
		- [Children:](#children)
- [Widget Attributes](#widget-attributes)
- [Examples](#examples)
	- [Use cases](#use-cases)
		- [Evenly Space](#evenly-space)
				- [(*fig. 1*)](#fig-1)
		- [Space by `flex` Ratio](#space-by-flex-ratio)
				- [(*fig. 2*)](#fig-2)
		- [Fill Remaining Space](#fill-remaining-space)
				- [(*fig. 3*)](#fig-3)
	- [Visualizations](#visualizations)
				- [(*img. 1*)](#img-1)
				- [(*img. 2*)](#img-2)
				- [(*img. 3*)](#img-3)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
The [`EXPANDED`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Expanded) widget is used as a direct child of either [`ROW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row) or [`COLUMN`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Column) and to equalize the space children take up and to match the parent's size. 

#### Ideals:
 - Use `EXPANDED` completely fill a row with the child(ren)
 - Use `EXPANDED` to create evenly spaced children where children are different relative dimensions
 - Be cautious of minimum and maximum size of the `ROW`/`COLUMN`, `EXPANDED` is a responsive wrapper which will expand and contract based on its parent's size, this can adversely space children an unintended/unconventional distance apart on large displays.

#### Restrictions: 
> `EXPANDED` does not increase the parent `ROW` / `COLUMN` size, the parent needs to be larger than the combined children to utilize `EXPANDED`'s wrapping expansion effect

> Some children have built in alignments causing them to appear not to be affected by an `EXPANDED` wrapper, an example is [`TEXT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Text). `TEXT` is left aligned for reading so if you need to expand a `TEXT` widget and align it center you would need to first wrap `TEXT` in a `ROW` with a `halign="center"` attribute to center it then `EXPAND` that row. [(*fig. 1*)](#fig-1) example shows a comparison, without the `EXPANDED` wrapper the `ROW` shrinks to the `TEXT` child making the `halign` attribute moot.

#### Parent: 
[`ROW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row) or [`COLUMN`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Column)

#### Children:
Any

## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| flex | Int | 1 | Sets the flex ratio, see [(*fig. 2*)](#fig-2) | |

## Examples

### Use cases

#### Evenly Space
###### (*fig. 1*)
```xml
<CONTAINER height="60" width="50%">
	<ROW valign="center">
		<EXPANDED>
			<BUTTON onclick="save()" color="transparent">
				<TOOLTIP text="Save">
					<ICON icon="save" color="white"/>
				</TOOLTIP>
			</BUTTON>
		</EXPANDED>
		<EXPANDED>
			<ROW halign="center"><TEXT color="blue">Expanded Example</TEXT></ROW>
		</EXPANDED>
		<EXPANDED>
			<TOOLTIP text="Disabled">
				<ICON size="60" icon="cancel" color="grey"/>
			</TOOLTIP>
		</EXPANDED>
	</ROW>
</CONTAINER>
```
Visual comparison of above example with and without `EXPANDED` [(*img. 1*)](#img-1)

#### Space by `flex` Ratio
###### (*fig. 2*)
`flex` works as a cumulative ratio, by default all `EXPANDED` items have a flex value of 1 and therefore each item contributes to the total flex value. In the below example the flex ratio is 1/2/1:4 we have 3 `EXPANDED` flex children, 1/2/1 and a total combined flex value of :4. This means each flex is `100% / 4 = 25%` of the parent `ROW`. Item 1 is `1 * 25% = 25%`, Item 2 is `2 * 25% = 50%` and item 3 is `1 * 25% = 25%`. Thats 25%/50%/25%:100% of the parent `ROW`.
```xml
<CONTAINER height="60" width="50%">
	<ROW valign="center">
		<EXPANDED flex="1">
			<BUTTON onclick="save()" color="transparent">
				<TOOLTIP text="Save">
					<ICON icon="save" color="white"/>
				</TOOLTIP>
			</BUTTON>
		</EXPANDED>
		<EXPANDED flex="2">
			<ROW halign="center"><TEXT color="blue">Expanded Example</TEXT></ROW>
		</EXPANDED>
		<EXPANDED flex="1">
			<TOOLTIP text="Disabled">
				<ICON size="60" icon="cancel" color="grey"/>
			</TOOLTIP>
		</EXPANDED>
	</ROW>
</CONTAINER>
```
Visual breakdown of above example with `flex` 1/2/1:4 [(*img. 2*)](#img-2)

#### Fill Remaining Space
###### (*fig. 3*)
You can also utilize `EXPANDED` to fill remaining space in a row, in the below example we only wrap the `ROW` child so that it expands as much as it can, pushing the children on either side to achieve a visually similar effect to a parent `ROW` with `halign="spacebetween"`. 
```xml
<CONTAINER height="60" width="50%">
	<ROW valign="center">
		<BUTTON onclick="save()" color="transparent">
			<TOOLTIP text="Save">
				<ICON icon="save" color="white"/>
			</TOOLTIP>
		</BUTTON>
		<EXPANDED>
			<ROW halign="center"><TEXT color="blue">Expanded Example</TEXT></ROW>
		</EXPANDED>
		<TOOLTIP text="Disabled">
			<ICON size="60" icon="cancel" color="grey"/>
		</TOOLTIP>
	</ROW>
</CONTAINER>
```
Visual example of using expanded to fill empty space in a row [(*img. 3*)](#img-3)

### Visualizations

###### (*img. 1*)
Template: [(*fig. 1*)](#fig-1)
![With/Without EXPANDED](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/EXPANDED-FIG1.png)

###### (*img. 2*)
Template: [(*fig. 2*)](#fig-2) displaying a 1/2/1:4 flex ratio
![EXPANDED with flex](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/EXPANDED-FIG2.png)
You can compare this to the above image example [(*fig. 1*)](#fig-1) with a 1/1/1:3 flex ratio

###### (*img. 3*)
Template: [(*fig. 3*)](#fig-3)
![EXPANDED to fill row](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/EXPANDED-FIG3.png)

### Other Widgets You May Find Useful:
- [`ROW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row) 
- [`COLUMN`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Column)

