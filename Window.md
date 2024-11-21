## **&lt;WINDOW/>** : [**&lt;BOX/>**](./Box)

The &lt;WINDOW/> widget creates an window overaly that can be moved, resized, and closed. 

## Attributes
| Name            | Type    | Default | Description | Req      |
|-----------------|---------|---------|-------------|----------|
| titlebar        | boolean |  true   |  If <b></i>false</b></i>, the defualt window style header is omitted |
| title           | string  |         |  The title to display in the window's header bar.           |
| resizable       | bool    |  true   |  If the window can be manually re-sized using the mouse or minimized or maximized by clicking on the minimize/maximize button in the header toolbar.|
| draggable       | bool    |  true   |  If the window can be manually moved by dragging the window using the mouse          |
| closable        | bool    |  true   |  If the window can be manually manually closed by clicking on the close button in the header toolbar. |
| modal           | bool    |  false  |  If the window is opened as <b></i>modal</b></i>           |
| dismissible     | bool    |  true   |  If <b></i>false</b></i> and <b></i>modal</b></i> is <b></i>true</b></i>, the window is not automatically dismissed when clicking outside of the window display. |

## Methods
<table>

<th>Name</th>
<th>Description</th>

<tr>
<td>
open
(
[
$${\color{blue}bool}$$ modal = false
]
) 
</td>
<td>
Opens the modal window. 
<br><br>
If <b><i>modal</b></i> is <b><i>true</b></i>, the window is displayed with a modal background curtain.
<br><br>
<img src="https://pad.fml.dev/images/wiki-show-example.png" height="12">&nbsp;&nbsp;<a href="https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/modal-example1.xml">See it in Action</a>
</td>
</tr>

<tr>
<td>
close
(
) 
</td>
<td>
Closes the modal window.
<br><br>
<img src="https://pad.fml.dev/images/wiki-show-example.png" height="12">&nbsp;&nbsp;<a href="https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/modal-example1.xml">See it in Action</a>
</td>
</tr>

</table>


### Examples
###### Template
```xml
<FML>
    <CENTER>
        <BOX color="#F0F0F0" width="370" height="120" center="true" radius="8">
            <PADDING all="10" halign="end" valign="center" >
                <BUTTON id="policybtn" visible="true" label="Please view and accept our policy to submit" onclick="m1.open()"/>
                <BUTTON id="submitbtn" enabled="false" label="Submit" onclick="toast('submitted');policybtn.visible.set(true);submitbtn.enabled.set(false);"/>
            </PADDING>
        </BOX>
    </CENTER>
    
    <MODAL id="m1" title="Policy" width="300" height="200" color="orange">
        <BOX valign="around" halign="center">
            <TEXT id="policy">Some Policy</TEXT>
            <ROW halign="around">
                <BUTTON label="Cancel" onclick="m1.close()"/>
                <BUTTON label="Agree" onclick="m1.close();policybtn.visible.set(false);submitbtn.enabled.set(true);"/>
            </ROW>
        </BOX>
    </MODAL>
</FML>
```
![Modal](https://fml.dev/images/docs/modal.gif)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/modal-example1.xml)
