
### Overview
The `MODAL` widget creates an overlaying panel that can be moved, (re)sized, and closed. 

##### Table of Contents <!-- omit in toc -->
- [Attributes :: VisibleWidget (inherited attributes)](#attributes--visiblewidget-inherited-attributes)
    - [Usage](#usage)
      - [Ideals:](#ideals)
  - [Restrictions](#restrictions)
  - [Examples](#examples)
        - [Template](#template)

## Attributes :: [VisibleWidget](./VisibleWidget) (inherited attributes)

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

<!-- | x      | int     | n/a     |     |
| y      | int     | n/a     |     |
| color  | color   | transparent |     | -->

#### Usage
Generally we discourage using modals, there are some negative UX tropes associated but there are real cases where it is a great option, below in the [example](#examples) we demonstrate where a user may need to agree to a policy before continuing. 
So weighing the options:
- Going to a new page to agree is more disruptive especially if the user may have already been interacting with the current page
- Initially hiding then showing a large policy inline using `visible` or a collapsed list will be confusingly out of place 
- **Opening a modal overlay before allowing submission so the user knows they will be returned after and everything they are submitting is still visible**


##### Ideals:
- Modals serve as a *call to action* for the user, they shouldn't be used as alerts or informational panels in most cases
- Avoid interrupting the flow of an app with a modal if the same view inline would work just as well
### Restrictions
- Ensure the `MODAL` is a direct child of the template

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
