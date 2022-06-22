## Overview

The [`INPUT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget creates an editable text field useful in forms where can be added automatically to a [`POSTBROKER`] on `complete()` or just as a standalone bindable field.

#### Table Of Contents
- [Overview](#overview)
    - [Table Of Contents](#table-of-contents)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Functional Attributes](#functional-attributes)
- [Entry Attributes](#entry-attributes)
- [Style Attributes](#style-attributes)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
  - [Other Pages You May Find Useful:](#other-pages-you-may-find-useful)

## Usage
- Record keyboard/keypad input from the user and map it to an `INPUT` field.

#### Ideals:
- Useful to set custom/unique/unmapped values in a form
- Useful in a standard template when there are fewer than 10 form fields and a postbroker can be manually defined.

#### Restrictions:
- The to bind to or set attributes of a input you must initialize the attribute, see example fo input icon: [`<INPUT id="i1a" />`](#examples)
- A [SELECT](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Select) is better suited if the user is expected to have a specific type of entry such as a country name, province, etc.

## Functional Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| id | String | n/a | id of the input, required for referencing |✔|
| value | String | null | The current value of the input field | |
| default | String | n/a | A default value to give the input field if value is null | |
| mandatory | bool | false | requires the field to be filled out in a form | |
| onchange | String | n/a | declares events to be called on change | |
| post | bool | true | control if the field will be part of a forms posting documents | |

## Entry Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| enabled | bool | true | when set to false greys the field to show its disabled | |
| editable | bool | true | allows/prevents the field being edited if a value is set | |
| allow | String | All | regex characters to allow | |
| deny | String | None | regex characters to block | |
| mask | String | null | # denote any characters, 0 denotes numeric. | |
| ~~capitalization~~ | String | string/text | other types: numeric, integer, boolean | | * in development
| ~~type~~ | String | string/text | other types: numeric, integer, boolean | | * in development
| keyboardinput | String | next | *mobile* keyboard input action (next, done, go, search, send) | |
| keyboardtype | String | text | *mobile* keyboard display type (text/url/name/number/numeric/datetime/<br/>emailaddress/phone/streetaddress/multiline) | |

## Style Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| hint  | String | null | The hint text that is displayed inside the input, and above when a value is entered. | |
| width | int | 200/width of parent | width of the input field | |
| size | int | 16 | Input font size | |
| bordercolor | List | Theme | The bordercolor, ="enabled, disabled, focus, error" | |
| textcolor | String | Theme | Input font color  ="enabled, disabled, hint, error" | |
| ~~style~~ | String | n/a | Input style | |
| ~~weight~~ | Int | n/a | Input Weight | |
| ~~lines~~ | Int | 1 | Number of lines the input can run  | |
| obscure | bool | false | Obscure the input visual (ex: passwords) | |
| clear | bool | false | Show the clear field button | |
| icon | String | n/a | Icon to prefix the input with | |
| border | String | null | "outline", "none", null | |
| dense | bool | false | Set true for a more compact version of the input for small areas | |
| halign | String | start | alignment of input  (start/end/center) | |



## Examples

```xml

<FORM id="inputform">
    <PAGE>
    <PADDING top="30" />
        <ROW width="100%">
            <!-- COLUMN 1 -->
            <EXPANDED>
                <COLUMN halign="center">
                    <CARD padding="10">
                        <INPUT id="i1a" hint="enter an icon name" icon="text_fields" onchange="set('i1a.icon', '{i1a}')" />
                        <INPUT id="i1b" obscure="true" value="password"/>
                        <INPUT id="i1c" value="{binding_that_does_not_exist}" default="placeholder" />
                        <INPUT id="i1d" color="green" border="true" clear="false"/>
                    </CARD>
                </COLUMN>
            </EXPANDED>
            <!-- COLUMN 2 -->
            <EXPANDED>
                <COLUMN halign="center">
                    <CARD padding="10">
                        <INPUT id="i2a" hint="hint" width="400" icon="dns" />
                        <INPUT id="i2b" value="preset" hint="editable" border="true" width="400" />
                        <INPUT id="i2c" value="editable=false" editable="false" width="400" color="red" icon="do_not_disturb" />
                        <INPUT id="i2d" value="enabled=false" enabled="false" width="400" color="red" icon="do_not_disturb" size="20" />
                    </CARD>
                </COLUMN>
            </EXPANDED>
            <!-- COLUMN 3 -->
            <EXPANDED>
                <COLUMN halign="center">
                    <CARD padding="10">
                        <INPUT id="i3a" hint="only number input" allow="1234567890." dense="true" halign="end" clear="false"/>
                        <INPUT id="i3b" hint="no symbol input" deny="!@#$%^&amp;*()_+-=" dense="true" halign="center" clear="false"/>
                        <INPUT id="i3c" icon="email" hint="email" dense="true" keyboardinput="next" keyboardtype="emailaddress" />
                        <INPUT id="i3d" icon="phone" hint="phone" dense="true" keyboardinput="done" keyboardtype="number" />
                    </CARD>
                </COLUMN>
            </EXPANDED>
        </ROW>
    </PAGE>
</FORM>

```
###### (*fig. a*)
12 different inputs using an assortment of `INPUT` `attributes` to test visually and interactively how each works.  

![INPUT Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/tree/main/doc/img/INPUT-figa.png)
###### (*img. a*)

### Other Pages You May Find Useful:
- [Form Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Form)
- [Databroker Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker)
- [Postbroker Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Postbroker)
- [Alarm Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Alarm)
- [Databinding Basics](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databinding-Basics)