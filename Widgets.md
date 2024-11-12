Widgets are the building block of ***Framework Markup Language***. Every page, or [template](./Fml), is composed of a hierarchy of widgets that collectively define the UI and make up the ***Widget Tree***. 

FML [template](./Fml)'s are coded using [xml](https://en.wikipedia.org/wiki/XML) syntax.

### Elements

Each widget ***element*** has an opening <b> &lt; </b> tag, a ***name*** and closing <b>&gt;</b> tag. The widget ***name*** is always **uppercase**.
For example, the [&lt;BOX](./Box) widget, in its simplest case, would be defined in markup as
```xml
<BOX/>
```

If the widget has one or more inner children, the tag is repeated
For example, lets assume [&lt;BOX](./Box) from the above example has a single [&lt;TEXT](./Text) widget as its child. That might look like:
```xml
<BOX>
  <TEXT value="hello world"/>
</BOX>
```
Notice that [&lt;TEXT](./Text) has a single ***attribute** defined called **value**. That take us to our next topic.

### Attributes

Widget attributes are used to customize the widgets appearance, state, and interaction with other widgets. Attributes are always defined using **lowercase**. This avoids conflicts with ***elements** with similar names and makes the code more readable.

Attribute values are somewhat restrictive in that only one attribute by the same name can be defined for the element to which it applies. Attribute values are also restrictive in that special characters cannot be used unless the are escaped or encoded. One workaround is this rule is to define the ***attribute*** as an ***element*** and wrap it value in <b>&lt;![CDATA[  ]]>)[https://en.wikipedia.org/wiki/CDATA]</b>.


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


