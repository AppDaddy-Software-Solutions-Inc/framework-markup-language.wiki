Databinding is perhaps the cornerstone of <b>Framework Markup Langauge</b> and one that sets it apart from many of its compiled counterparts. It is used in many instances, from getting and setting data, to changing the appearance and funtion of display widgets.

Bound data is always defined inside of curley braces **{}** along with the <b>id</b> of the widget and the <b>attribute</b> that is being bound to. This is often referred to as ***dot notation***.

## Binding Syntax

→ <b>{</b><i>@scope</id>.<b>id</b>.<i>attribute</i>.<i>node1.node2 ... </i>:<i>offset</i><b>}</b>

where

- <b>@</b> (<i>Optional</i>) indicates 2-way binding. When the widget target ***attribute*** being bound to changes, the source ***attribute*** is automatically changed and when the source ***attribute*** changes, the bound target ***attribute*** is automatically changed.  

- **scope** (<i>Optional</i>) is the id of the target [scope](./Scope). If not supplied, FML walks up the scope tree to find the widget with the specified **id**. 
      
- **id** (<i>Required</i>) is the **id** of target widget. In cases where the widget is referencing its own attributes, for clarity, you can use the ***this*** qualifier in place of **id**. To refer to the id of the widget's parent, you can use the ***parent** qualifier in place of the parent's **id**.

- **attribute** (<i>Optional</i>) is the **id** of the target attribute. If **attribute** is omitted, it defualts to the **value** attribute, so specifying ***{id}** is equivalent to ***{id.value}**.

- **node1.node2 ...** (<i>Optional</i>) is used to reference a widget's json **data** attribute to specify specific nodes within the json tree structure.

- **offset** (<i>Optional</i>) is used only when the **attribute** being bound is a ***list***. In these instances, **offset** represents the position in the list. If not supplied it defaults to 0, the first element. 

###### Example #1 : a simple binding using just the <b>id</id> to a single variable's value {v1}
```xml
<VAR id="v1" value="hello world"/>
<TEXT value="The value of v1 is {v1} and v1.value is {v1.value}"/>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/databinding-example1.xml)

###### Example #2 : a simple binding to dynamically set and change the color of the screen
```xml
<FML color="{radio1}">  
  <RADIO id="radio1" layout="row" value="red">
      <OPTION label="red"/>
      <OPTION label="green"/>
      <OPTION label="blue"/>
   </RADIO>  
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/databinding-example2.xml)

###### Example #3 : a simple binding to the SYSTEM [scope](./Scope) 
```xml
<TEXT value="Screen size is ({SYSTEM.screenwidth},{SYSTEM.screenheight}}"/>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/databinding-example3.xml)


## Other Widgets You May Find Useful:
- [Scope](./Scope)
- [Widget](./Widget)
- [Evaluations](./Evaluations)
- [Events](./Events)