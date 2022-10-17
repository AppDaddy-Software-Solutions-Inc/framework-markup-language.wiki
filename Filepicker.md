## Overview

The [`FILEPICKER`](./Filepicker-Widget) widget displays a clickable [`BUTTON`](./Button-Widget) that opens a file-picker in WEB, or the camera gallery in MOBILE. When a file is chosen, [`FILEPICKER`](./Filepicker-Widget) encodes the file in base 64 and displays that file beside the button.

<br/>



#### Table Of Contents

- [Overview](#overview)
    - [Table Of Contents](#table-of-contents)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
  - [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
Anywhere the user needs to choose a file.

#### Ideals:
- For files that can be any format including images.

#### Restrictions:
- If `Maximum` is set to 1, the file will replace the [`FILEPICKER`](./Filepicker-Widget) button.
- The final file if a `Maximum` is set will always replace the filepicker button.
- You should never bind to the value of FILEPICKER as it can crash the application if it is very large or being evaluated.


<br/>
<br/>


##Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id          | String     | null   | The id of the widget used for databinding. |
| visible   | Bool     | true   | Setting the widgets visibility. |
| mandatory      | Bool     | false   | Alerts a user when trying to submit a form without checking the widget. |
| editable       |  Bool | true   |  Sets whether or not the user can check the box. |
| enabled       | Bool  | true   | Greys out the widget, as well as setting editable to false|
| databroker        | String   | null   | The databroker id tied to the widgets data-bindings. See [`DATABROKER`](./Databroker-Widget). |
| value        | String   | null   | The initial value that the widget will mark as selected, can be a list seperated by commas. |
| post       | Bool   | null   | Allows the field to be posted when visibility on the widget or its parent is false. If it is false it will never post the value. If left as null, it will post if visible. |
| minimum       | Int   | null   | The minimum amount of files the [`FILEPICKER`] will accept. |
| maximum      | Int   | null   | The maximum amount of files the [`FILEPICKER`] will accept. |
| width      | Int   | 50   | The width of the tile. |
| height  | Int   | 50   | The height of the tile. |
| icon | Icon | upload_file | Filepicker button icon |
| color  | Color | Theme.primary | Color of the icon |
| onchange | String | n/a | declares events to be called on change | |
| buttonmode | bool | false | Stops the selected file from replacing the icon thumbnail when selected. Will only work if `maximum="1"`. | |
| isempty | bool | true | Returns true if the list is empty. | |


<br/>
<br/>


## Examples
<br/>

```xml
<TEMPLATE>
<FORM id="form">
<POSTBROKER id="save" url="/api/document/load">
   <BODY>
      <FILES>
         <FILE>{filepicker.value}</FILE>
         <FILE>{filepicker.value:1}</FILE>
         <FILE>{filepicker.value:2}</FILE>
         <table_key>334</table_key>
         <document_type_key>15</document_type_key>
         <table_name>TICKET</table_name>
      </FILES>
   </BODY>
</POSTBROKER>
   <COLUMN>
      <BUTTON label="Save" onclick="complete('form')"/>
      <CARD>
         <FILEPICKER id="filepicker" post="true" maxiumum="3"/>
      </CARD>
    </COLUMN>
</FORM>

</TEMPLATE>
```

An example of [`FILEPICKER`](./Filepicker-Widget) with 3 files tied to a postbroker.
###### (*fig. a*)


<br/>
<br/>

![Filepicker Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/ATTACHMENT-figa.png)
###### (*img. a*)


<br/>
<br/>



### Other Widgets You May Find Useful:
- [Databroker Widget](./Databroker)
- [Databroker Widget](./Postbroker)
<br/>
<br/>
<br/>