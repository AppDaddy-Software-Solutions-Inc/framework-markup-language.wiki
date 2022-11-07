## Overview

The [`CHECKBOX`](./Checkbox) widget creates a list of [`OPTION`](./Option) widgets with one or more checkable boxes. The `CHECKBOX` returns its value(s) as a list.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
    - [Children:](#children)
- [Checkbox Attributes](#checkbox-attributes)
- [Examples](#examples)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
A [`CHECKBOX`](./Checkbox) is for when a user input requires selecting a variable number of options.

#### Ideals:
- Present the question posed to the user above the `CHECKBOX` widget so it follows the standard Q&A order
- In most cases `CHECKBOX` `OPTION`s should be in a vertical column which is the default `layout`  

#### Restrictions:
- If a user is intended to select no more than a single option use a [`RADIO`](./Radio) or the [`SELECT`](./Select) widget

#### Children:
`OPTION` which takes a `value` and a `label` see the [Example](#examples) for use.

## Checkbox Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id          | string     | null   | The id of the widget used for data binding. |
| visible   | bool     | true   | Setting the widgets visibility. |
| mandatory      | bool     | false   | Alerts a user when trying to submit a form without checking the widget. |
| editable       |  Bool | true   |  Sets whether or not the user can check the box. |
| enabled       | bool  | true   | Greys out the widget, as well as setting editable to false|
| data        | string   | null   | The Datasource id tied to the widgets data-bindings. See [Datasources](./Datasources). |
| value        | List   | []   | Hold the current options selected list of the checkbox, can not be preset  |
| width        | int / %   | null   | The width of the widgets text field. |
<!-- | size        | int   | null   | The size of the checkbox options icon. | -->
<!-- | color        | string   | null   | The color of the checkbox options icon | -->
| post       | bool   | null   | Allows the field to be posted when visibility on the widget or its parent is false. If it is false it will never post the value. If left as null, it will post if visible. |
| onchange | string | n/a | declares events to be called on change | |
| layout | string | column | Orientation to layout the options, recommended not to use 'row' | |

## Examples

![Checkbox](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/checkbox.png)

```xml
<COL valign="center" halign="between">
    <CHECKBOX id="checkboxinput" size="30">
        <OPTION value="a" label="A"/>
        <OPTION value="b" label="B"/>
        <OPTION value="c" label="C"/>
        <OPTION value="d" label="D"/>
    </CHECKBOX>
    <TEXT value="Checkbox: {checkboxinput}" />
</COL>
```

A `CHECKBOX` populated by a [`DATA`](./Datasources#Data) Datasource
```xml
<FML>
    <COL center="true">
        <CHECKBOX id="monthcheckbox" data="MONTHS" size="30">
            <OPTION value="{data.month}" label="{data.month}"/>
        </CHECKBOX>
	</COL>

	<DATA id="MONTHS" root="ROWS.ROW">
        <VALUE>
            <![CDATA[<ROWS>
                <ROW>
                    <month>January</month>
                </ROW>
                <ROW>
                    <month>February</month>
                </ROW>
                <ROW>
                    <month>March</month>
                </ROW>
                <ROW>
                    <month>April</month>
                </ROW>
                <ROW>
                    <month>May</month>
                </ROW>
                <ROW>
                    <month>June</month>
                </ROW>
                <ROW>
                    <month>July</month>
                </ROW>
                <ROW>
                    <month>August</month>
                </ROW>
                <ROW>
                    <month>September</month>
                </ROW>
                <ROW>
                    <month>October</month>
                </ROW>
                <ROW>
                    <month>November</month>
                </ROW>
                <ROW>
                    <month>December</month>
                </ROW>
            </ROWS>]]>
        </VALUE>
    </DATA>
</FML>
```

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/checkbox-example1.xml?title=Checkbox&nbsp;Example1)

---

## Other Widgets You May Find Useful:
- [RADIO](./Radio)
- [SELECT](./Select)
- [FORM](./Form)
- [Datasources](./Datasources)
