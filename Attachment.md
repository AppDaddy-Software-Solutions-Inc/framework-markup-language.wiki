## Overview

The [`ATTACHMENT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) widget displays a clickable [`BUTTON`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) that opens a file-picker in WEB, or the camera gallery in MOBILE. When a file is chosen, [`ATTACHMENT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) encodes the file in base 64 and displays that file beside the button.

<br/>



#### Table Of Contents

- [Attributes](#attributes)
- [Usage](#Usage)
  - [Ideals](#ideals)
  - [Restrictions](#restrictions)
- [Examples](#examples) 
  - [fig. a](#figa) 
  - [img. a](#imga) 

<br/>


## Usage
Anywhere the user needs to choose a file.

#### Ideals:
- For files that can be any format including images.

#### Restrictions:
- If `Maximum` is set to 1, the file will replace the [`ATTACHMENT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) button.
- The final file if a `Maximum` is set will always replace the attachment button.
- You should never bind to the value of ATTACHMENT as it can crash the application if it is very large or being evaluated.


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
| databroker        | String   | null   | The databroker id tied to the widgets data-bindings. See [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget). |
| value        | String   | null   | The initial value that the widget will mark as selected, can be a list seperated by commas. |
| post       | Bool   | null   | Allows the field to be posted when visibility on the widget or its parent is false. If it is false it will never post the value. If left as null, it will post if visible. |
| minimum       | Int   | null   | The minimum amount of files the [`ATTACHMENT`] will accept. |
| maximum      | Int   | null   | The maximum amount of files the [`ATTACHMENT`] will accept. |
| width      | Int   | 50   | The width of the tile. |
| height  | Int   | 50   | The height of the tile. |
| icon | Icon | upload_file | Attachment button icon |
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
         <ATTACHMENT id="filepicker" post="true" maxiumum="3"/>
      </CARD>
    </COLUMN>
</FORM>

</TEMPLATE>
```

An example of [`ATTACHMENT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) with 3 files tied to a postbroker.
###### (*fig. a*)


<br/>
<br/>

![Attachment Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/ATTACHMENT-figa.png)
###### (*img. a*)


<br/>
<br/>



### Other Widgets You May Find Useful:
- [Databroker Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker)
- [Databroker Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Postbroker)
<br/>
<br/>
<br/>