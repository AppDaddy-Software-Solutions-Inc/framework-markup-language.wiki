## Overview  <!-- omit in toc -->
`ALARM` is used in `FORM` to monitoring user input and enable validation and/or feedback in real-time.

### **NOTE**:
`Alarm` is currently ongoing a overhaul and has been deprecated for the time being, some features may not work as described below

#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
      - [Children:](#children)
- [Widget Parameters](#widget-parameters)
- [Examples](#examples)
        - [Form with 3 fields checking the length of an input and for unique selections](#form-with-3-fields-checking-the-length-of-an-input-and-for-unique-selections)
  - [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

   
## Usage
Alarms are great for guiding user input within and including the `FORM`. You can indicate to a user when an invalid/notable input has been entered and the user can take action based on that feedback. It can also be used to add a pre-emptive level of validity to forms on the client side.

#### Ideals:
Use 1 alarm for each UI visual you want to display, a parent can have multiple alarms and they can be as simple or as complex as you choose but the check to see if the alarm is going off will only be able to resolve true/false. 

#### Restrictions: 
Alarms (within a parent) and the parent itself must have unique ids
Alarms can be a child of the following widgets:
- [Checkbox](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Checkbox)
- [Datepicker](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Datepicker)
- [Input](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Input)
- [Radio](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Radio)
- [Scribble](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Scribble)
- [Select](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Select)
- [Slider](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Slider)
- [Switch](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Switch)

##### Children:
n/a


## Widget Parameters

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| id | String |   n/a  | id of the Alarm for referencing | ✔ |
| value | String |   n/a  | Eval to trigger the alarm | ✔ |


## Examples

###### Form with 3 fields checking the length of an input and for unique selections 
```xml
<FML>
    <FORM>
        <PADDING all="20">
            <BOX color="#66356974" width="318" expand="false">
                <TEXT size="12" weight="bold">Enter your name</TEXT>
                <INPUT id="input1" mandatory="true" enabled="true">
                    <ALARM id="namelength">
                        <![CDATA[=(length({input1}) < 2)]]>
                    </ALARM>
                </INPUT>
                <PADDING top="10" />
                <VAR id="length" value="=length({input1})" />
                <CONTAINER height="20" width="300">
                    <TEXT size="12" weight="bold" color="orange" label="You need to enter a name longer than 1 character" visible="={input1.alarm} == 'namelength'" />
                </CONTAINER>
            </BOX>
            <BOX color="#66356974" expand="false">
                <TEXT size="12" weight="bold">Choose a primary office</TEXT>
                <SELECT id="input2" mandatory="true" enabled="true" value="Kingston" visible="{input1.alarm} != ''">
                    <ALARM id="sameoffice" value="={input2} == {input3}"/>
                    <OPTION></OPTION>
                    <OPTION>London</OPTION>
                    <OPTION>Atlanta</OPTION>
                    <OPTION>Kingston</OPTION>
                </SELECT>
                <BOX height="20" width="300">
                    <TEXT size="12" weight="bold" color="orange" label="You can't have the same primary and secondary offices" visible="={input2.alarm} == 'sameoffice')" />
                </BOX>
            </BOX>
            <BOX color="#66356974" expand="false">
                <TEXT size="12" weight="bold" visible="={input1.alarm} != ''">Choose a secondary office</TEXT>
                <SELECT id="input3" mandatory="true" enabled="true" value="">
                    <ALARM id="sameoffice" value="={input2} == {input3}" />
                    <OPTION></OPTION>
                    <OPTION>London</OPTION>
                    <OPTION>Atlanta</OPTION>
                    <OPTION>Kingston</OPTION>
                </SELECT>
                <BOX height="20" width="300">
                    <TEXT size="12" weight="bold" color="orange" label="You can't have the same secondary and primary offices" visible="={input3.alarm} == 'sameoffice')" />
                </BOX>
            </BOX>
            <BOX color="#66356974" expand="false">
                <TEXT>input1 alarm: {input1.alarm}</TEXT>
                <TEXT>input2 alarm: {input2.alarm}</TEXT>
                <TEXT>input3 alarm: {input3.alarm}</TEXT>
                <TEXT>input1 alarming: {input1.alarming}</TEXT>
                <TEXT>input2 alarming: {input2.alarming}</TEXT>
                <TEXT>input3 alarming: {input3.alarming}</TEXT>
            </BOX>
            <BOX color="#66356974" expand="false">
                <BUTTON onclick="" label="submit">

                </BUTTON>
            </BOX>
        </PADDING>
    </FORM>
</FML>
```

### Other Widgets You May Find Useful:
- [Form](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Form)
- [Eval](./Eval)
