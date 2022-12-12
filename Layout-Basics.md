## Overview

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;How an FML WIDGET lays-out and interacts with other widgets within a TEMPLATE is the fundamental aspect to understand in order to quickly and effectively build UI that is both responsive and flexible. Widgets by nature are written as they are displayed due to the syntax of the FML language. It should be simple and straight forward for a developer to garner the structure and responsiveness of a page by glancing at the TEMPLATE. Although WIDGETS will all have their own unique characteristics and attributes to customize layout, most widgets will fall into one of four layout rules by default:

1) The widget will expand to its parents constraints in all directions.
2) The widget will expand to its parents constraints in only one direction, and shrink to its child in the other.
3) The widget has a fixed size
4) The widget will contract to the size of its child.

As you can see, the layout rules are highly dependent on where the WIDGET exists within the TEMPLATE tree, with the exception of rule 3. Each rule is ordered by commonality with 1-3 being the most common cases, and 4 being reserved for specific widgets by default. Although these are the basic rules for all widgets, they can be interchanged and overridden based on attributes that the developer sets. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;All basic layouts are made up of 7 widgets: BOX, STACK, ROW, COLUMN, SCROLL, CENTER and EXPAND. Although widgets like BOX can lay their children out in the form of a ROW, COL, or STACK, it is important to use the simplest widget that fits the use case whenever possible. For instance, if the developer desires a layout showing multiple widgets aligned horizontally, with no background features, one would use a ROW rather than an empty BOX with the attribute layout="row". If additionally, a user requires either aesthetic elements to be around the children, such as a border, or requires the layout of those children to change between a row or column based on a defined evaluation, a user would instead choose a BOX utilizing its larger attribute selection. Although the performance values of these two cases are nearly indistinguishable, it is important to follow this guideline for readability of TEMPLATES and to avoid over cluttering with unnecessary attributes.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;One of the major focus' of FML is to provide flexible layout options for all platforms. The way this is done is ultimately up to the developer, as they will have to choose if there are major differences between a mobile and web view, or if they would like to use WIDGETS such as TABLE that are better suited for large screens. In all, there are 4 major ways we can do this:

1) Create a separate template based on the SYSTEM platform. This is for when the differences between one view and another differ greatly in order to reduce clutter.

2) Create separate views withing the template based on the SYSTEM platform or screensizes. This is for when the differences between parts of a template differ greatly, but the majority of the template remains the same.

3) Size major elements based on SYSTEM screen width and height, or use % height which will size a widget to a % of its parents size within the same template. This is great for very responsive sizing where elements are required to be a certain ratio up the chain.

4) Use flexible attributes and widgets such as EXPANDED, CENTER, layout, minheight, maxheight, expand and align. These can be combined with any of the above strategies to create responsive layouts that meet all use cases, or used independently to create highly responsive layouts. Remember, these attributes can all be changed dynamically in response to the SYSTEM platform or SYSTEM screenwidths.

As you can see, layout in FML is expandable, customisable, and ultimately cross-platform-minded by default.




#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Examples](#examples)
        - [(*fig. b*)](#fig-b)
        - [(*fig. b*)](#fig-b-1)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
Databinding is used to miniplate the UI and associated data.

#### Ideals:
- To manipulate data in conjunction with EVENTS.
- To populate a widget or multiple widgets.

#### Restrictions:
- Databinding to objects can only be found within their defined scopes.
- Object ids within a scope must be unique.
- Only bindable attributes will update state when bound to or modified (most attributes are bindable).

## Examples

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