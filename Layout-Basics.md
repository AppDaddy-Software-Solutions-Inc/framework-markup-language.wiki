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

Example of **halign** attribute on rows:

```
<ROW halign='start'>   <SQ>S</SQ><SQ>T</SQ><SQ>A</SQ><SQ>R</SQ><SQ>T</SQ>                     </ROW>
<ROW halign='end'>     <SQ>E</SQ><SQ>N</SQ><SQ>D</SQ>                                         </ROW>
<ROW halign='center'>  <SQ>C</SQ><SQ>E</SQ><SQ>N</SQ><SQ>T</SQ><SQ>E</SQ><SQ>R</SQ>           </ROW>
<ROW halign='between'> <SQ>B</SQ><SQ>E</SQ><SQ>T</SQ><SQ>W</SQ><SQ>E</SQ><SQ>E</SQ><SQ>N</SQ> </ROW>
<ROW halign='around'>  <SQ>A</SQ><SQ>R</SQ><SQ>O</SQ><SQ>U</SQ><SQ>N</SQ><SQ>D</SQ>           </ROW>
<ROW halign='evenly'>  <SQ>E</SQ><SQ>V</SQ><SQ>E</SQ><SQ>N</SQ><SQ>L</SQ><SQ>Y</SQ>           </ROW>
```

![halign](https://i.imgur.com/JsBOqKh.png)