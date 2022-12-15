## Overview

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;How an FML WIDGET lays-out and interacts with other widgets within a [`TEMPLATE`](./Template) is the fundamental aspect to understand in order to quickly and effectively build UI that is both responsive and flexible. Widgets by nature are written as they are displayed due to the syntax of the FML language. It should be simple and straight forward for an FML developer to garner the structure and responsiveness of a page by glancing at the [`TEMPLATE`](./Template). Although Widgets will all have their own unique characteristics and attributes to customize layout, most Widgets will behave in one of the following ways:

- The widget will expand to fill its parent in all directions such as [`BOX`](./Box) or [`TABLE`](./Table).
- The widget will contract to the size of its child in all directions such as [`BOX`](./Box) with the `expand="false"` attribute or [`TOOLTIP`](./Tooltip). This can also be viewed as the child pushing the parent out to force it to be its(the child's) same size or larger.
- The widget will expand to fill its parent in only one, its main-axis, direction, and shrink to its child in the other, cross-axis, direction such as [`ROW`](./Row) or [`COLUMN`](./Column).
- The widget will expand or contract as one of the above, but is limited to a minimum or maxiumum size such as [`BUTTON`](./Button).
- The widget has a pre determined fixed size such as [`INPUT`](./Input) and [`ICON`](./Icon).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;As you can see, the layout rules are highly dependent on where the Widget exists within the [`TEMPLATE`](./template)'s Widget tree, with the exception of widgets that are given a hard size. Although these are the basic layout behaviors for all widgets, they can be interchanged and overridden based on attributes that the developer specifies, as well as blended by using attributes such as `minwidth` and `maxwidth` on widgets that either expand or contract. Sizes are given in a dimension of logical pixels. When giving a widget a specific size, if within another fixed size widget you must take into account that some widgets take up more size than specified such as [`BUTTON`](./Button) due to its drop shadow and hover affect area. This will lead to a 200lpx width button overflowing a 200lpx width box.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;All basic layouts are made up of 7 widgets wrapped in a [`TEMPLATE`](./Template): [`BOX`](./Box), [`STACK`](./Stack), [`ROW`](./Row), [`COLUMN`](./Column), [`SCROLL`](./Scroll), [`CENTER`](./Center) and [`EXPAND`](./Expand). Although widgets like [`BOX`](./Box) can lay their children out in the form of a [`ROW`](./Row), [`COLUMN`](./Column), or [`STACK`](./Stack), and therefore inherit their possible children and attributes, it is important to use the simplest widget that fits the use case whenever possible. For instance, if the developer desires a layout showing multiple widgets aligned horizontally, with no background features, one would use a [`ROW`](./Row) rather than an empty [`BOX`](./Box) with the attribute `layout="row"`. If additionally, a user requires either aesthetic elements to be around the children, such as a `border`, or requires the layout of those children to change between a `row` or `column` based on the device platform, a user would instead choose a [`BOX`](./Box) utilizing its larger attribute selection. Although the performance values of these two cases are nearly indistinguishable, it is important to follow this guideline for readability of [`TEMPLATE`](./Template)s and to avoid over cluttering with unnecessary attributes.

<br/>
<br/>

## Flexible Layouts

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;One of the major focus points of [FML](https://fml.dev/) is to provide flexible layout options for all platforms. The way this is done is ultimately up to the developer, as they will have to choose if there are major differences between a mobile and web view, or if they would like to use Widgets such as [`TABLE`](./Table) that are better suited for large screens. In all, there are 4 major ways we can do this:

1) Create a separate template based on the [SYSTEM](./Global-Bindings) platform. This is for when the differences between one view and another differ greatly in order to reduce clutter.

2) Create separate views within the template based on the [SYSTEM](./Global-Bindings) platform or screen sizes. This is for when the differences between parts of a [`TEMPLATE`](./Template) differ greatly, but the majority of the [`TEMPLATE`](./Template) remains the same. These views can be created using the `visible` attributes on outer layout Widgets, or with a widget like [`INCLUDE`](./Include).

3) Size major elements based on [SYSTEM](./Global-Bindings) screen width and height, or use % `height` which will size a widget to a % of its parent's size within the same [`TEMPLATE`](./Template). This is great for very responsive sizing where elements are required to be a certain ratio within the tree.

4) Use flexible attributes and widgets such as [`EXPANDED`](./Expanded), [`CENTER`](./Center), `layout`, `expand`, `wrap`, `minheight`, `maxheight` and `align`. These can be combined with any of the above strategies to create responsive layouts that meet all use cases, or used independently to create highly responsive layouts. Remember, these attributes can all be changed dynamically in response to the [SYSTEM](./Global-Bindings) platform or [SYSTEM](./Global-Bindings) screenwidths.

As you can see, layout in FML is expandable, customizable, and ultimately cross-platform-minded by default.

## Spacing and Alignment


 <br/>
<br/>

 <br/>
<br/>

## Examples

<br/>
<br/>

## Stack Layout

## Row / Column Layouts

## Row / Column Alignment

#### Attributes

| Name     | Type   | Req | Default | Description                                                                                                           |
|----------|--------|:---:|---------|-----------------------------------------------------------------------------------------------------------------------|
| halign   | string |     | start   |     Horizontal axis alignment of children                                                                                                                  |
| valign   | string |     | start   |     Vertical axis alignment of children                                                                                                                  |
| expanded | bool   |     | false   | Sets the main axis to expand to parent.  *If you know the size of the main axis it is recommended to use width/height |
| width    | double |     | null    | Sets a width and expands axis to it. *Recommended for use in Row                                                      |
| height   | double |     | null    | Sets a height and expands axis to it. *Recommended for use in Column.                                                 |

### Vertical & Horizontal Alignment (default to '_start_')

'_**center**_': Puts as much space as possible on the outer sides forcing all children to the center of the axis

'_**start**_': Puts as much space after the children squishing them to the start of the axis

'_**end**_': Puts as much space before the children squishing them to the end of the axis

'**_spacebetween_**' or '**_between_**': Determines a space to put between each child that is the same.

'**_spaceevenly_**' or '**_evenly_**': Determines a space to put at the start, end and between each child that is the same.

'_**spacearound**_' or '**_around_**': A hybrid approach adding a bit of space on each end of the axis with the rest evenly spaced between children.

***

### Examples

#### Row layout `halign` alignment:

```xml
<FML>
    <BOX layout="column">
        <ROW halign="start">   
            <BTN type="elevated" radius="0" onclick="" color="redaccent"><TXT>S</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="redaccent"><TXT>T</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="redaccent"><TXT>A</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="redaccent"><TXT>R</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="redaccent"><TXT>T</TXT></BTN>                     
        </ROW>
        <ROW halign="end">     
            <BTN type="elevated" radius="0" onclick="" color="purpleaccent"><TXT>E</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="purpleaccent"><TXT>N</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="purpleaccent"><TXT>D</TXT></BTN>                                         
        </ROW>
        <ROW halign="center">  
            <BTN type="elevated" radius="0" onclick="" color="lightblue"><TXT>C</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="lightblue"><TXT>E</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="lightblue"><TXT>N</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="lightblue"><TXT>T</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="lightblue"><TXT>E</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="lightblue"><TXT>R</TXT></BTN>           
        </ROW>
        <ROW halign="between"> 
            <BTN type="elevated" radius="0" onclick="" color="green"><TXT>B</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="green"><TXT>E</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="green"><TXT>T</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="green"><TXT>W</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="green"><TXT>E</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="green"><TXT>E</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="green"><TXT>N</TXT></BTN> 
        </ROW>
        <ROW halign="around">  
            <BTN type="elevated" radius="0" onclick="" color="amber"><TXT>A</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="amber"><TXT>R</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="amber"><TXT>O</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="amber"><TXT>U</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="amber"><TXT>N</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="amber"><TXT>D</TXT></BTN>           
        </ROW>
        <ROW halign="evenly">  
            <BTN type="elevated" radius="0" onclick="" color="deeporange"><TXT>E</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="deeporange"><TXT>V</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="deeporange"><TXT>E</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="deeporange"><TXT>N</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="deeporange"><TXT>L</TXT></BTN>
            <BTN type="elevated" radius="0" onclick="" color="deeporange"><TXT>Y</TXT></BTN>           
        </ROW>
    </BOX>
</FML>
```

![halign](https://fml.dev/assets/images/docs/row-alignment.png)

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/layout-basics-example1.xml?title=Layout&nbsp;Basics&nbsp;Example1)

#### Column layout `valign` alignment:

```xml
<FML>
    <BOX layout="row">
        <COL valign="start">   
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="redaccent"><TXT>S</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="redaccent"><TXT>T</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="redaccent"><TXT>A</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="redaccent"><TXT>R</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="redaccent"><TXT>T</TXT></BTN>                     
        </COL>
        <COL valign="end">     
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="purpleaccent"><TXT>E</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="purpleaccent"><TXT>N</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="purpleaccent"><TXT>D</TXT></BTN>                                         
        </COL>
        <COL valign="center">  
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="lightblue"><TXT>C</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="lightblue"><TXT>E</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="lightblue"><TXT>N</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="lightblue"><TXT>T</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="lightblue"><TXT>E</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="lightblue"><TXT>R</TXT></BTN>           
        </COL>
        <COL valign="between"> 
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="green"><TXT>B</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="green"><TXT>E</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="green"><TXT>T</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="green"><TXT>W</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="green"><TXT>E</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="green"><TXT>E</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="green"><TXT>N</TXT></BTN> 
        </COL>
        <COL valign="around">  
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="amber"><TXT>A</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="amber"><TXT>R</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="amber"><TXT>O</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="amber"><TXT>U</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="amber"><TXT>N</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="amber"><TXT>D</TXT></BTN>           
        </COL>
        <COL valign="evenly">  
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="deeporange"><TXT>E</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="deeporange"><TXT>V</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="deeporange"><TXT>E</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="deeporange"><TXT>N</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="deeporange"><TXT>L</TXT></BTN>
            <BTN height="100" width="100" type="elevated" radius="0" onclick="" color="deeporange"><TXT>Y</TXT></BTN>           
        </COL>
    </BOX>
</FML>
```

![valign](https://fml.dev/assets/images/docs/column-alignment.png)