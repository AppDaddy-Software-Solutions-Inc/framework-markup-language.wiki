## Overview

The [`INPUT`](./Input) widget creates an editable text field to take in, edit, update, validate and mask  user data. The [`INPUT`](./Input) widget is a `FormField` widget, but can be used outside of a [`FORM`](./Form) as well.

#### Table of Contents <!-- omit in toc -->
- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Functional Attributes](#functional-attributes)
- [FormField Attributes](#formfield-attributes)
- [Entry Attributes](#entry-attributes)
- [Style Attributes](#style-attributes)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
  - [Other Pages You May Find Useful:](#other-pages-you-may-find-useful)

## Usage
- Allow a user to interact with and enter keyboard data.

#### Ideals:
- Set unique values in a form.
- Useful in a standard template when there are fewer than 10 form fields and a [`POST`](./Post) can be manually defined.

#### Restrictions:
- A [SELECT](./Select) is better suited if the user is expected to have a specific type of entry such as a country name, province, etc.

## Attributes :: [FormField](./FormField) (inherited attributes)
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| id | string | n/a | id of the input, required for referencing |✔|
| value | string | null | The current value of the input field | |
| default | string | n/a | A default value to give the input field if value is null | |
| onchange | event | null | The string of events executed on value change. | |
| onfocuslost | event | null | The string of events executed when focus is lost. | |

## Entry Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| allow | string | All | regex characters to allow | |
| deny | string | None | regex characters to block | |
| type | string | null | Shorthand for a mix of masking and validation. Can be 'email', 'phone', 'currency', 'cvc', 'credit', 'bool', 'numeric', 'int', 'expire'. | |
| mask | string | null | The masking used for formatting typed characters. Uses [Flutter Multi Formatter](https://pub.dev/packages/flutter_multi_formatter) for masking. | |
| keyboardinput | string | next | *mobile* keyboard input action (next, done, go, search, send) | |
| keyboardtype | string | text | *mobile* keyboard display type (text/url/name/number/numeric/datetime/emailaddress/phone/streetaddress/multiline) | |
| clear | bool | false | If the clear button is shown. | |
| length | int | null | The max length in characters allowed. | |


## Style Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| width | int | 200/width of parent | width of the input field | |
| size | int | 16 | Input font size | |
| bordercolor | List | Theme | The bordercolor, ="enabled, disabled, focus, error" | |
| textcolor | List, colors | Theme | Input font color  ="enabled, disabled, hint, error" | |
| radius | int | 2 | The radius of the border. | |
| lines | int | 1 | Number of lines the input can run  | |
| obscure | bool | false | Obscure the input visual (ex: passwords) | |
| clear | bool | false | Show the clear field button | |
| icon | string | n/a | Icon to prefix the input with | |
| border | string | null | "outline", "none", null | |
| dense | bool | false | Set true for a more compact version of the input for small areas | |
| halign | string | start | alignment of input  (start/end/center) | |
| padding | int | 2 | The padding around the characters in the field. | |

## Examples

###### (*fig. a*)
3 inputs using the various attributes and showing the error state. 
```xml
<FML>
    <BOX center="true">
        <INPUT id="mobile" mask="### ### ####" allow="0-9" width="70%" maxwidth="300" radius="99" value="" hint="Mobile Number no area code" keyboardtype="number" />
        <INPUT id="mobiletype" type="phone" width="70%" maxwidth="300" radius="99" hint="Mobile Number autodetect"/>
        <INPUT id="Password" type="password" width="70%" maxwidth="300" radius="99" hint="Password type"/>
    </BOX>
</FML>
``` 

###### (*img. a*)
![INPUT Example](https://fml.dev/assets/images/docs/INPUT-figa.png)

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/input-example1.xml&amp;title=Input&nbsp;Example1)

### Other Pages You May Find Useful:
- [`ALARM`](./Alarm)
- [`FORM`](./Form)
- [`SELECT`](./Select)