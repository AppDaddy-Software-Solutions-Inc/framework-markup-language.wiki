
## Overview

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The [WIDGET] is the building block of the entire UI in AppDaddy's RTS-CORE software. Each [`TEMPLATE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Template) , which is a WIDGET in its own, is composed of a hierarchy of widgets called PARENT and CHILD/CHILDREN widgets that collectively define the UI and make up the Widget Tree. Most WIDGETS can take multiple children, although some can only take specialized or specific children. Further, some widgets such as HEADER can only have a specific parent in order to be displayed. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A WIDGET is composed of its opening an closing <TAGS></TAGS> that wrap its children, the attributes on each <TAG attribute=""/>, as well as in most cases, its parent WIDGET. ATTRIBUTES are used to further modify and control both a widgets initial appearance, state, and interactions with other widgets. An attribute can also be defined as <ATTRIBUTE><ATTRIBUE/> within the WIDGET as a child. Most attributes can be bound to and updated dynamically as they are bindables.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To create a dynamic environment, Each widget is able to modify and update its state based on user interactions, databinding, and EVENTS. These can be triggered based on user defined EVENTS, or in some cases, hardcoded functionality of widgets such as opening the camera with a tap on the CAMERA widget. Each widget inherits the attributes below from the base Widget class.






<br/>



#### Table Of Contents

- [Usage](#Usage)
  - [Ideals](#ideals)
  - [Restrictions](#restrictions)
- [Examples](#examples) 
  - [fig. a](#figa) 
  - [img. a](#imga) 
  - [fig. b](#figb)
  - [img. b](#imgb) 

<br/>


## Usage
The WIDGET is used in conjunction with other widgets and its own attributes to build the UI.


#### Ideals:
- To define the UI of a project.
- To add/modify layout and display elements of the UI.
- To add/modify data and event based elements of the UI.

#### Restrictions:
- Some widgets cannot take multiple children.
- Some widgets can only have specific parents/children in order to be displayed correctly.
- Some attributes are not OBSERVABLES, and therefore cannot be updated dynamically.

<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | String | null   | The id of the widget used for data-binding. |
| visible         | Bool   | true   | Sets the visibility of the widget. |
| busy          | Bool | null   | If the widget is displaying its busy spinner. |

<br/>
<br/>


<br/>
<br/>


## Examples
<br/>

```xml

<PARENT>
    <WIDGET attribute="">
       <CHILD>
       </CHILD>
    </WIDGET>
</PARENT>
```
###### (*fig. a*)

The basic structure of widget trees. The `<WIDGET>` in this example is also considered the parent of the `<CHILD>`.
<br/>
<br/>

```xml

<TEMPLATE>
    <CARD width="600" height="300" elevation="10" padding="50" color="blue">
    </CARD>
</TEMPLATE>
```
###### (*fig. a*)


A [CARD](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Card)  widget with multiple attributes.

```xml
<TEMPLATE>
<INPUT id="inputvalue" value=""/>
<TEXT color="eval(contains('{inputvalue}', 'He')?'green':'red')" label="Succeeded?"/>
</TEMPLATE>


```
###### (*fig. b*)

A databound TEXT widget that returns a color based on the users input.

<br/>
<br/>
<br/>



### Other Widgets You May Find Useful:
- [Container](https://github.com/x2ecom/core-client/wiki/Container)
- [Databroker](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker) 
- [Template](https://github.com/x2ecom/core-client/wiki/Template)
<br/>
<br/>
<br/>