## **&lt;MODAL/>** : [**&lt;BOX/>**](./Box)

The `MODAL` widget creates an overlaying panel that can be moved, (re)sized, and closed. 

### Restrictions
- Ensure the `MODAL` is a direct child of the template.

## Attributes
| Name   | Type    | Default | Req |
|--------|---------|---------|:---:|
| title  | string  |   n/a   |     |
| width  | int / % | shrinks |     |
| height | int / % | shrinks |     |
| resizable   | bool |  true  |     |
| draggable   | bool |  true  |     |
| modal       | bool |  true  |     |
| closable    | bool |  true  |     |
| dismissible | bool |  true  |     |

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
