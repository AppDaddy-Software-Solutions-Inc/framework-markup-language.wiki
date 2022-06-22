## Overview  <!-- omit in toc -->
`ALARM` is supplementary to `FORM` for monitoring user input and enabling validation or feedback in real-time.

#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
      - [Children:](#children)
- [Widget Parameters](#widget-parameters)
- [Examples](#examples)
        - [(*img. a*)](#img-a)
        - [(*fig. a*)](#fig-a)
  - [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

   
## Usage
Alarms are great for guiding user input within and including the `FORM`. You can indicate to a user when an invalid/notable input has been entered and the user can take action based on that feedback. It can also be used to add a pre-emptive level of validity to forms on the client side.

#### Ideals:
Use 1 alarm for each UI visual you want to display, a parent can have multiple alarms and they can be as simple or as complex as you choose but the check to see if the alarm is going off will only be able to resolve true/false. 

#### Restrictions: 
Alarms (within a parent) and the parent itself must have unique ids
Alarms can be a child of the following widgets:
- [Form](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Form)
- [Input](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Input)
- [Checkbox](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Checkbox)
- [Radio](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Radio)
- [Attachment](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment)
- [Scribble](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Scribble)

##### Children:
n/a


## Widget Parameters

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
|var name |var type | The default value of the variable | A brief description of the variables function |✔|
| id | String |   n/a  | id of the Alarm for referencing | ✔ |


## Examples

![Alarm Example from code below](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/ALARM-FIGA.png)
###### (*img. a*)
```xml
<T>
    <HEADER height="20">
        <BREADCRUMB backgroundcolor="#669FCFC8" color="#0C4755" height="20" />
    </HEADER>

    <FORM id="form1">
        <PAGE>
            <SHAPE height="100%" color="#66277E8C">
                <SHAPE width="100%" height="20%" color="#660C4755">
                    <CARD height="70" width="318" color="#0C4755" visible="=(('{input1.alarm}' == 'namelength') || ('{input2.alarm}' == 'sameoffice') || ('{input3.alarm}' == 'sameoffice'))">
                        <CENTER>
                            <ROW valign="center">
                                <ICON icon="report" color="red"></ICON>
                                <PADDING left="6" />
                                <TEXT align="baseline" color="red">Incomplete Field(s)</TEXT>
                            </ROW>
                        </CENTER>
                    </CARD>
                </SHAPE>
                <SHAPE color="#66025A6C">
                    <CENTER>
                        <COLUMN>
                            <PADDING all="20">
                                <CARD color="#66356974" width="318">
                                    <TEXT size="12" weight="bold">Enter your name</TEXT>
                                    <INPUT id="input1" mandatory="true" enabled="true">
                                        <ALARM id="namelength">
                                            <![CDATA[=(length('{input1}') < 2)]]>
                                        </ALARM>
                                    </INPUT>
                                    <PADDING top="10" />
                                    <VAR id="length" value="=length('{input1}')" />
                                    <CONTAINER height="20" width="300">
                                        <TEXT size="12" weight="bold" color="orange" label="You need to enter a name longer than 1 character" visible="=('{input1.alarm}' == 'namelength')" />
                                    </CONTAINER>
                                </CARD>
                                <CARD color="#66356974">
                                    <TEXT size="12" weight="bold">Choose a primary office</TEXT>
                                    <SELECT id="input2" mandatory="true" enabled="true" value="Kingston">
                                        <ALARM id="sameoffice">
                                            <![CDATA[eval('{input2}' == '{input3}')]]>
                                        </ALARM>
                                        <OPTION></OPTION>
                                        <OPTION>London</OPTION>
                                        <OPTION>Atlanta</OPTION>
                                        <OPTION>Kingston</OPTION>
                                        <VISIBLE>{eval('{input1.alarm}' != '')}</VISIBLE>
                                    </SELECT>
                                    <CONTAINER height="20" width="300">
                                        <TEXT size="12" weight="bold" color="orange" label="You can't have the same primary and secondary offices" visible="=('{input2.alarm}' == 'sameoffice')" />
                                    </CONTAINER>
                                </CARD>
                                <CARD color="#66356974">
                                    <TEXT size="12" weight="bold">Choose a secondary office</TEXT>
                                    <SELECT id="input3" mandatory="true" enabled="true" value="">
                                        <ALARM id="sameoffice">
                                            <![CDATA[eval('{input2}' == '{input3}')]]>
                                        </ALARM>
                                        <OPTION></OPTION>
                                        <OPTION>London</OPTION>
                                        <OPTION>Atlanta</OPTION>
                                        <OPTION>Kingston</OPTION>
                                        <VISIBLE>{eval('{input1.alarm}' != '')}</VISIBLE>
                                    </SELECT>
                                    <CONTAINER height="20" width="300">
                                        <TEXT size="12" weight="bold" color="orange" label="You can't have the same secondary and primary offices" visible="=('{input3.alarm}' == 'sameoffice')" />
                                    </CONTAINER>
                                </CARD>
                            </PADDING>
                        </COLUMN>
                    </CENTER>
                </SHAPE>
                <SHAPE width="100%" color="#660C4755">
                    <BUTTON type="flat" id='sb'>
                        <STATE id="lightsoff" type="flat" onenter="set('sb.state','lightson')">
                            <PADDING all="20">
                                <TEXT size="64" color="#3F5F68" label="Submit"/>
                            </PADDING>
                        </STATE>
                        <STATE id="lightson" type="flat" onexit="set('sb.state','lightsoff')" onclick="">
                            <PADDING all="20">
                                <TEXT size="64" color="#9FCFC8" label="Submit"/>
                            </PADDING>
                        </STATE>
                    </BUTTON>
                </SHAPE>
            </SHAPE>
        </PAGE>
    </FORM>
</T>
```
###### (*fig. a*)

<!--
A brief comment on the code / image displayed, with the figure number above for reference purposes. 
-->

### Other Widgets You May Find Useful:
- [Form](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Form)
- [Input](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Input)
- [Checkbox](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Checkbox)
- [Radio](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Radio)
- [Attachment](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment)
- [Scribble](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Scribble)
