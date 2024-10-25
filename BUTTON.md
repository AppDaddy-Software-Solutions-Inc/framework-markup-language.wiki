## **&lt;BUTTON/>** : [&lt;BOX/>](./Box)

The **&lt;BUTTON>** or **&lt;BTN>** widget provides a stylized way for a user to execute an event with a tap/click to perform one or more actions. **&lt;BUTTON/>** accepts any widgets as children to stylize the widget.

 **&lt;BUTTON>** has a cooldown of 0.3 seconds to prevent multiple clicks within the period (see <b>debounce</b> below).

## Attributes
| Name    | Type   | Default | Description | Req |
|---------|--------|---------|-------------|-----|
| type    | string |  text       | Valid types are <b>text</b>, <b>outlined</b>, or <b>elevated</b> |   |
| label   | string |  | Label is a shortcut to supplying the body of the button. A &ltlBUTTON\> widget can specify a **label** or can wrap one or more other widgets as its body. |  
| enabled | bool   | true | Set the button state. If **false**, the  button's **onclick** event id disabled |    |
| debounce | int | 300 | Subsequent button clicks within the specified period are ignored. Time is in milliseconds. Set debounce=0 to disable.   |    |

## [Events](./Events)
| Name            | Description |
|-----------------|-------------|
| onclick  | A list of `;` separated [event](./Events)'s to [evaluate](./Eval) and execute when the button is clicked. If not supplied the buttons **enabled** property is automatically set to **false** | 


#### Button Types

###### Text 

![text](https://fml.dev/images/docs/buttontext.png)

###[Text](#text-button) buttons are the least intrusive button with very simple styling. You can provide a label attribute, a 
**&lt;TEXT/>** child or directly insert text as a child. 

###### Elevated

![elevated](https://fml.dev/images/docs/buttonelevated.png)

[Elevated](#elevated-button) buttons are indicative of a 3d button to give a strong indication they are interactable. Tip: You can style an elevated button into a traditional 'FAB' using radius.

###### Outlined

![Outlined Button](https://fml.dev/images/docs/buttonoutlined.png)

[Outlined](#outlined-button) buttons are transparent in the center letting the background through with a thin border. They are good for highlighting an action subtly with a short straightforward text child. 

## Examples

###### *Example #1 : simple text button*

![text](https://fml.dev/images/docs/buttontext.png)

```xml
  <BUTTON label="Text Button" onclick="toast('Clicked!', 1)" radius="36" color="orange" />
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/button-example1.xml)

###### *Example #2 : simple elevated button*

![elevated](https://fml.dev/images/docs/buttonelevated.png)

```xml
<BUTTON id="elevatedbtn" type="elevated" label="*Elevated Button*" onclick="elevatedbtn.color.set('random'); txt.color.set('random');" radius="36" color="grey" />
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/button-example2.xml)

###### *Example #3 : simple outlined button*

![Outlined Button](https://fml.dev/images/docs/buttonoutlined.png)

```xml
<BUTTON id="outlinedbtn" type="outlined" onclick="{outlinedbtn.type} == 'outlined' ? outlinedbtn.type.set('elevated') : outlinedbtn.type.set('outlined')" radius="36" color="green">
    <ICON icon="keyboard_arrow_right" color="lightgreen" />
        Outlined Button
</BUTTON>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/button-example3.xml)

### Other Links You May Find Useful:
- [Events](./Event)
- [Evaluations](./Eval)
- [&lt;BOX/>](./Box)
- [&lt;TEXT/>](./Text)
- [&lt;LINK/>](./Link)
- [&lt;GESTURE/>](./Gesture)
