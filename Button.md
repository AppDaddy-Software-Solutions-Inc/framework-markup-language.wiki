## BUTTON : [BOX](./Box)

The **&lt;BUTTON>** or **&lt;BTN>** widget provides a stylized way for a user to execute an event with a tap/click to perform one or more actions. **&lt;BUTTON/>** accepts any widgets as children to stylize the widget.

#### Restrictions: 
- Buttons have a cooldown of 0.3 seconds to prevent misclicking buy default.
- if you need something to be intractable without the button styling or overlay, consider [Link](./Link)


## Attributes
| Name    | Type   | Default | Description | Req |
|---------|--------|---------|-------------|-----|
| type    | string |  text       | Button styles: outline / elevated. |   |
| label   | string | Label acts as a default text if none is provided and as an accessibility name. |  |
| enabled | bool   | true | Disables button onclick if set to false. |    |
| debounce | int | 300 | Does not allow clicking during debounce time after a click, in ms. |    |

## Events
| Name            | Description |
|-----------------|-------------|
| onclick  | onclick action(s) that happens when clicked, if not supplied the buttons `enabled` will be set to false| 


#### Button Types
###### Text 
[Text](#text-button) buttons are the least intrusive button with very simple styling. You can provide a label attribute, a 
**&lt;TEXT/>** child or directly insert text as a child. 

###### Elevated
[Elevated](#elevated-button) buttons are indicative of a 3d button to give a strong indication they are interactable. Tip: You can style an elevated button into a traditional 'FAB' using radius.

###### Outlined
[Outlined](#outlined-button) buttons are transparent in the center letting the background through with a thin border. They are good for highlighting an action subtly with a short straightforward text child. 

## Examples

###### (*Elevated Button*)

![Elevated Button](https://fml.dev/images/docs/buttonelevated.png)
```xml
<BUTTON id="elevatedbtn" type="elevated" onclick="elevatedbtn.color.set('random');" radius="36" color="random">
    <ICON icon="border_color" color="white" />
    Elevated Button
</BUTTON> 
```

---

###### (*Outlined Button*)

![Outlined Button](https://fml.dev/images/docs/buttonoutlined.png)
```xml
<BUTTON id="outlinedbtn" type="outlined" onclick="{outlinedbtn.type} == 'outlined' ? outlinedbtn.type.set('elevated') : outlinedbtn.type.set('outlined')" radius="36" color="green">
    <ICON icon="keyboard_arrow_right" color="lightgreen" />
        Outlined Button
</BUTTON>
```

---

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/button-example1.xml)

### Other Links You May Find Useful:
- [Event](./Event)
- [Eval](./Eval)
- [Box](./Box)
- [Text](./Text)
- [Link](./Link)
