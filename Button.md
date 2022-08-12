## Overview  <!-- omit in toc -->
The `<BUTTON>` widget provides a stylized way for a user to execute an event with a tap/click to perform one or more actions.

#### Table Of Contents
- [Usage](#usage)
    - [Button Types](#button-types)
        - [Text](#text)
        - [Outlined](#outlined)
        - [Elevated](#elevated)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
      - [Children:](#children)
- [Attributes](#attributes)
- [Examples](#examples)
        - [(*Text Button*)](#text-button)
        - [(*Elevated Button*)](#elevated-button)
        - [(*Outlined Button*)](#outlined-button)
  - [Other Links You May Find Useful:](#other-links-you-may-find-useful)


## Usage

#### Button Types
###### Text 
[Text Button (*fig. a*)](#Text%20Button)
Flat buttons are the easiest to customize and the least intrusive, they can take on any content and blend well as they are lightly stylized. 
*Minimum Width: 88px, Minimum Height: 36px

###### Outlined
[Outlined Button (*fig. b*)](#fig-b)
Raised buttons are indicative of a 3d button to give a clear indication they are clickable. They are great are holding most content but should only be used in clear action instances.
eg: A login screen contains a raised button to login but the password reset and create account are flat buttons to not distract from the flow.

###### Elevated
[Elevated Button (*fig. c*)](#fig-c)
Outline buttons are transparent in the center letting the background through with a thin border. They are good for highlighting an action subtly with a short straightforward text child. 
*Ensure the color has contrast with the background they are presented on.

#### Ideals:
- Limit the amount of buttons on each screen to as few as functionally possible. 
- If a screen requires a lot of buttons group them by function and use similar styling.
- Allocate space respectful to how important their function is
- Text should be short, concise and in plain language

#### Restrictions: 
- Buttons do have a minimum size that aligns with device usability standards 72px by 36px.
- Buttons have a cooldown of 0.25 seconds to prevent misclicking, if you need something to be interactable numerous times in quick succession use a [Link](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Link)

##### Children:
Any- build a custom button, by default children will be centered in an expandable row.

## Attributes

| Name    | Type   | Req | Defaults to      | Description                                                                   |
|---------|--------|:---:|------------------|-------------------------------------------------------------------------------|
| type    | String |  ✔  | text       | Button styles: flat / raised / outline / icon / fab                            |
| onclick  | eval/event/uri |  | n/a | onclick action(s) that happens when clicked, if null the button will be disabled |
| label   | String | ✔ | first text child/ '' | Label acts as a default text if none is provided and as an accessibility name |
| color   | Color  |     | theme   | Base color style for the button                                                    |
| width   | double |     | varies              | Sets a button width preventing children from expanding the button      |
| radius  | double |     | 36              | Rounds the corners of the button                                           |
| enabled | bool   |     | true             | Disables button onclick if set to false                                   |


## Examples

###### (*Text Button*)

![Text Button](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/buttontext.png)
```xml
<BUTTON label="Text Button" onclick="toast('Clicked!')" radius="36" color="purple" />
```

---

###### (*Elevated Button*)

![Elevated Button](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/buttonelevated.png)
```xml
<BUTTON id="elevatedbtn" type="elevated" onclick="set('elevatedbtn.color', 'random');" radius="36" color="random">
    <ICON icon="border_color" color="white" />
    Elevated Button
</BUTTON> 
```

---

###### (*Outlined Button*)

![Outlined Button](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/buttonoutlined.png)
```xml
<BUTTON id="outlinedbtn" type="outlined" onclick="outlinedbtn.type == 'outlined' ? outlinedbtn.set('elevated', type) : outlinedbtn.set('outlined', type)" radius="36" color="green">
    <ICON icon="keyboard_arrow_right" color="lightgreen" />
        Outlined Button
</BUTTON> 
```

---

### Other Links You May Find Useful:
- [Event](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Event)
- [Eval](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Eval)
- [Box](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Box)
- [Text](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Text)
- [Link](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Link)
