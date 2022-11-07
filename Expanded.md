## Overview  <!-- omit in toc -->
[`EXPANDED`](./Expanded) when used within a [`ROW`](./Row), [`COLUMN`](./Column), or [`BOX`](./Box) using the respective `layout` of row or column, expands its unsized children to fill and share the remaining space within the parent widget based on its flex factor.

#### Table of Contents <!-- omit in toc -->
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
The [`EXPANDED`](./Expanded) widget is used as a direct child of either [`ROW`](./Row) or [`COLUMN`](./Column) to fill and share the space children take up within their parent. 

#### Ideals:
 - Use [`EXPANDED`](./Expanded) completely fill a row with the child(ren).
 - Use [`EXPANDED`](./Expanded) to create evenly spaced children where children are different relative dimensions.
 - Be cautious of minimum and maximum size of the [`ROW`](./Row)/[`COLUMN`](./COLUMN), [`EXPANDED`](./Expanded) is a responsive wrapper which will expand and contract based on its parent's size, this can adversely space children an unintended/unconventional distance apart on large displays.

#### Restrictions: 
- [`EXPANDED`](./Expanded) does not increase the parent [`ROW`](./Row)/[`COLUMN`](./COLUMN) size, the parent needs to be larger than the combined children to utilize [`EXPANDED`](./Expanded)'s wrapping expansion effect.

- If `wrap` is enabled, [`EXPANDED`](./Expanded) will grow its child to force wrapping of the widget.


- Some children have built in alignments causing them to appear not to be affected by an `EXPANDED` wrapper, an example is [`TEXT`](./Text). [`TEXT`](./Text) is left aligned for reading so if you need to expand a [`TEXT`](./Text) widget and align it center you would need to first wrap [`TEXT`](./Text) in a [`ROW`](./Row) with a `halign="center"` attribute to center it then [`EXPANDED`](./Expanded) that row. [(*fig. 1*)](#fig-1) example shows a comparison, without the [`EXPANDED`](./Expanded) wrapper the [`ROW`](./Row) shrinks to the [`TEXT`](./Text) child making the `halign` attribute moot.

#### Parent: 
[`ROW`](./Row), [`COLUMN`](./Column) or [`BOX`](./Box) when `layout="row or col/column"`

#### Children:
Any

## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| flex | int | 1 | Sets the flex ratio, see [(*fig. 2*)](#fig-2) | |

## Examples

### Use cases

#### Evenly Space
###### (*fig. 1*)
```xml
<BOX height="60" width="50%">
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
</BOX>
```
Visual comparison of above example with and without `EXPANDED` [(*img. 1*)](#img-1)

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/expanded-example1.xml?title=Expanded&nbsp;Example1)

#### Space by `flex` Ratio
###### (*fig. 2*)
`flex` works as a cumulative ratio, by default all `EXPANDED` items have a flex value of 1 and therefore each item contributes to the total flex value. In the below example the flex ratio is 1/2/1:4 we have 3 `EXPANDED` flex children, 1/2/1 and a total combined flex value of :4. This means each flex is `100% / 4 = 25%` of the parent `ROW`. Item 1 is `1 * 25% = 25%`, Item 2 is `2 * 25% = 50%` and item 3 is `1 * 25% = 25%`. Thats 25%/50%/25%:100% of the parent `ROW`.
```xml
<BOX height="60" width="50%">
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
</BOX>
```
Visual breakdown of above example with `flex` 1/2/1:4 [(*img. 2*)](#img-2)

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/expanded-example2.xml?title=Expanded&nbsp;Example2)

#### Fill Remaining Space
###### (*fig. 3*)
You can also utilize `EXPANDED` to fill remaining space in a row, in the below example we only wrap the `ROW` child so that it expands as much as it can, pushing the children on either side to achieve a visually similar effect to a parent `ROW` with `halign="spacebetween"`. 
```xml
<BOX height="60" width="50%">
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
</BOX>
```
Visual example of using expanded to fill empty space in a row [(*img. 3*)](#img-3)

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/expanded-example3.xml?title=Expanded&nbsp;Example3)

### Visualizations

###### (*img. 1*)
Template: [(*fig. 1*)](#fig-1)
![With/Without EXPANDED](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/EXPANDED-FIG1.png)

###### (*img. 2*)
Template: [(*fig. 2*)](#fig-2) displaying a 1/2/1:4 flex ratio
![EXPANDED with flex](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/EXPANDED-FIG2.png)
You can compare this to the above image example [(*fig. 1*)](#fig-1) with a 1/1/1:3 flex ratio

###### (*img. 3*)
Template: [(*fig. 3*)](#fig-3)
![EXPANDED to fill row](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/EXPANDED-FIG3.png)

## Other Widgets You May Find Useful:
- [`ROW`](./Row) 
- [`COLUMN`](./Column)

