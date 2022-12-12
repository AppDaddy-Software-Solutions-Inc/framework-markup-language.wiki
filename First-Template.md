## Overview

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To start, we are going to build a reproduction of the Flutter Counter App. This is a simple application, but it satisfies the criteria for databinding, layout, and responsiveness.

First, we start by creating the template. As best practice, we give it a version number and title.

```
<FML version="1.0" title="Counter-Page">
</FML>
```

Next, we will look at the layout requirements. There is a header with a title at the top, a floating action button in the bottom right with an icon, and text with the counter below it in a column in the center. Lets start with the outer body. We need a CENTERED column, and a POSITIONED button.

```
<FML version="1.0" title="Counter-Page">
     <CENTER>
          <COL>
          </COL>
     </CENTER>
     <POS bottom="10" right="10">
     </POS>
</FML>
```

Lets then add the header with centered text.

```
<FML version="1.0" title="Counter-Page">
     <HEADER>
          <CENTER>
                <TEXT value="FML Demo Home Page"/>
          </CENTER>
     </HEADER>
     <CENTER>
          <COL>
          </COL>
     </CENTER>
     <POS bottom="10" right="10">
     </POS>
</FML>
```

And now the remaining text for the column, the button, and add our alignment attributes to position the children within the column.

```
<FML version="1.0" title="Counter-Page">
     <HEADER>
          <CENTER>
                <TEXT value="FML Demo Home Page"/>
          </CENTER>
     </HEADER>
     <CENTER>
          <COL center="true">
               <TEXT value="You have pushed the button this many times:"/>
               <TEXT value="0"/>
          </COL>
     </CENTER>
     <POS bottom="10" right="10">
          <BTN>
          </BTN>
     </POS>
</FML>
```

Now, we need to note that we require an ID for the text, as it is the only item that we will be manipulating with events and databinding, as well as an onclick="" event for the button in order to preform an action when it is pressed.

```
<FML version="1.0" title="Counter-Page">
     <HEADER>
          <CENTER>
                <TEXT value="FML Demo Home Page"/>
          </CENTER>
     </HEADER>
     <CENTER>
          <COL center="true">
               <TEXT value="You have pushed the button this many times:"/>
               <TEXT id="clicknumber" value="0"/>
          </COL>
     </CENTER>
     <POS bottom="10" right="10">
          <BTN onclick="">
          </BTN>
     </POS>
</FML>
````

Next, we add the icon to our button from the Flutter Icons Library.

```
<FML version="1.0" title="Counter-Page">
     <HEADER>
          <CENTER>
                <TEXT value="FML Demo Home Page"/>
          </CENTER>
     </HEADER>
     <CENTER>
          <COL center="true">
               <TEXT value="You have pushed the button this many times:"/>
               <TEXT id="clicknumber" value="0"/>
          </COL>
     </CENTER>
     <POS bottom="10" right="10">
          <BTN onclick="" type="fab">
               <ICON icon="add">
          </BTN>
     </POS>
</FML>
```

Before we do our function, lets get the sizing correct by adjusting the HEADER height, the text sizing, and the button sizing.

```
<FML version="1.0" title="Counter-Page">
     <HEADER height="46">
          <CENTER>
                <TEXT value="FML Demo Home Page" style="h6"/>
          </CENTER>
     </HEADER>
     <CENTER>
          <COL center="true">
               <TEXT value="You have pushed the button this many times:"/>
               <TEXT id="clicknumber" value="0" style="h4"/>
          </COL>
     </CENTER>
     <POS bottom="10" right="10">
          <BTN onclick="" width="40" height="50" radius="50">
               <ICON icon="add"/>
          </BTN>
     </POS>
</FML>
```

Now to create the increments! We will use the set() event to set the value of clicknumber `clicknumber.set`, and in that event we will evaluate the current value of clicknumber and add 1 using `{clicknumber} + 1`.

```
<FML version="1.0" title="Counter-Page">
     <HEADER height="46">
          <CENTER>
                <TEXT value="FML Demo Home Page" style="h6"/>
          </CENTER>
     </HEADER>
     <CENTER>
          <COL center="true">
               <TEXT value="You have pushed the button this many times:"/>
               <TEXT id="clicknumber" value="0" style="h4"/>
          </COL>
     </CENTER>
     <POS bottom="10" right="10">
          <BTN onclick="clicknumber.set({clicknumber} + 1);" width="40" height="50" radius="50">
               <ICON icon="add"/>
          </BTN>
     </POS>
</FML>
```


And now for some final styling to match the colors. In a full app we would use the THEME, but in this case we can simply set attributes.

```
<FML version="1.0" title="Counter-Page">
     <HEADER height="46" color="blue">
          <CENTER>
                <TEXT value="FML Demo Home Page" style="h6" color="white"/>
          </CENTER>
     </HEADER>
     <CENTER>
          <COL center="true">
               <TEXT value="You have pushed the button this many times:"/>
               <TEXT id="clicknumber" value="0" style="h4"/>
          </COL>
     </CENTER>
     <POS bottom="10" right="10">
          <BTN onclick="clicknumber.set({clicknumber} + 1);" width="40" height="50" radius="50" color="blue">
               <ICON icon="add" color="white"/>
          </BTN>
     </POS>
</FML>
```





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