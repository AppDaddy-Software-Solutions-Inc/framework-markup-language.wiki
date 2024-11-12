Widgets are the building block of ***Framework Markup Language***. Every page, or [template](./Fml), is composed of a hierarchy of widgets that collectively define the UI and make up the ***Widget Tree***. 

FML [template](./Fml)'s are coded using [xml](https://en.wikipedia.org/wiki/XML) syntax.

### Elements

Each widget ***element*** has an opening <b> &lt; </b> tag, a ***name*** and closing ** /> ** tag that wrap its children. The widget ***name*** is always **uppercase**.

For example, the [&lt;BOX](./Box) widget, in its simplest case, woudl be defined in markup as
```xml
<BOX/>
```

Widget's define ***attributes***. Attributes are used to customize the widgets appearance, state, and interaction with other widgets. An attribute can also be defined as `<ATTRIBUTE><ATTRIBUE/>` within the WIDGET as a child. Most attributes can be bound to and updated dynamically as they are bindables. Attributes are case insensitive.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To create a dynamic environment, Each widget is able to modify and update its state based on user interactions, [databinding]((./Databinding-Basics), and [EVENTS](./Event). These can be triggered based on user defined [EVENTS](./Events), or in some cases, hardcoded functionality of widgets such as opening the camera with a tap on the [`CAMERA`](./Camera) widget. Each widget inherits the attributes below from the base Widget class.


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | string | null   | The id of the widget used for data-binding. |
| visible         | bool   | true   | Sets the visibility of the widget. |
| busy          | bool | null   | If the widget is displaying its busy spinner. |

## Examples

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

```xml

<FML>
    <BOX width="600" height="300" elevation="10" padding="50" color="blue">
    </BOX>
</FML>
```
###### (*fig. a*)

A [BOX](./Box)  widget with multiple attributes.

```xml
<FML>
     <INPUT id="inputvalue" value=""/>
     <TEXT color==contains({inputvalue}, 'He')?'green':'red'" label="Succeeded?"/>
</FML>

```
###### (*fig. b*)

A databound [`TEXT`](./Text) widget that returns a color based on the users input.


