Databinding is perhaps the cornerstone of <b>Framework Markup Langauge</b> and one that sets it apart from many of its compiled counterparts. It is used in many instances, from getting and setting data, to changing the appearance and funtion of display widgets.

Bound data is always defined inside of curley braces **{}** along with the <b>id</b> of the widget and the <b>attribute</b> that is being bound to. This is often referred to as ***dot notation***.

## Binding Syntax

→ <b>{</b><i>@scope</id>.<b>id</b>.<i>attribute</i>.<i>node1.node2 ... </i>:<i>offset</i><b>}</b>

where

- **@** (<i>Optional</i>) indicates 2-way binding. 

- **scope** (<i>Optional</i>) is the id of the target [scope](./Scope). If not supplied, FML walks up the scope tree to find the widget with the specified **id**. 
      
- **id** (<i>Required</i>) is the **id** of target widget. In cases where the widget is referencing its own attributes, for clarity, you can use the ***this*** qualifier in place of **id**. To refer to the id of the widget's parent, you can use the ***parent** qualifier in place of the parent's **id**.

- **attribute** (<i>Optional</i>) is the **id** of the target attribute. If **attribute** is omitted, it defualts to the **value** attribute, so specifying ***{id}** is equivalent to ***{id.value}**.

- **node1.node2 ...** (<i>Optional</i>) is used to reference a widget's json **data** attribute to specify specific nodes within the json tree structure.

- **offset** (<i>Optional</i>) is used only when the **attribute** being bound is a ***list***. In these instances, **offset** represents the position in the list. If not supplied it defaults to 0, the first element. 

Binding to **data** in a [data source](./DataSource) uses dot notation to traverse down the JSON tree starting at the defined ***root*** attribute. All data widgets must specify ***id.data*** to reference this information. This can be as simple as ***{id.data***. *node* ***}*** if *node* is at the immediate ***root*** of the json tree. If, for example, *node* is 3 levels deep, the binding might look like ***{id.data.node.node.node}***. 

Unless *scope** is defined, data bindings are restricted to the scope tree in which they are defined. Bindings look up the scope tree for the widget with the specified **id**. Widget **id**'s are unique within their defined scope.

## Other Widgets You May Find Useful:
- [Scope](./Scope)
- [Widget](./Widget)
- [Evaluations](./Evaluations)
- [Events](./Events)