Databinding is perhaps the cornerstone of <b>Framework Markup Langauge</b> and one that sets it apart from many of its compiled counterparts. It is used in many instances, from getting and setting data, to changing the appearance and funtion of display widgets.

Bound data is always defined inside of curley braces **{}** along with the <b>id</b> of the wiget and the widget's <b>attribute</b> being bound. This is commonly referred to in FML as ***Dot Notation***.

**Dot Notation** follows a simple syntax grammar → **{scope.id.attribute** *.node1..node2 ... .nodeN* **:offset}**

where

- **scope** (Optional) is the id of the [scope](./Scope) where the widget was created. If not supplied, FML walks up the scope tree to find the widget with the specified **id**. 
      
- **id** (Required) is the **id** of widget being bound. In cases where the widget is referencing its own attributes, for clarity, you can use the ***this*** qualifier in place of **id**. To refer to the id of the widget's parent, you can use the ***parent** qualifier in place of the parent's **id**.

- **attribute** (Optional) is the **id** of widget's attribute being bound to. If **attribute** is omitted, it i=defualts to the **value** attribute.

- **node1.node2 ...** (Optional) is used to reference a widget's json **data** attribute to specify specific nodes within the json tree structure.

- **offset** (Optional) is used only when the **attribute** being bound is a ***list***. In these instances, **offset** represents the position in the list. If not supplied it defaults to 0, the first element. 

Binding to **data** in a [data source](./DataSource) uses dot notation to traverse down the JSON tree starting at the defined ***root*** attribute. All data widgets must specify ***id.data*** to reference this information. This can be as simple as ***{id.data***. *node* ***}*** if *node* is at the immediate ***root*** of the json tree. If, for example, *node* is 3 levels deep, the binding might look like ***{id.data.node.node.node}***. 

Unless *scope** is defined, data bindings are restricted to the scope tree in which they are defined. Bindings look up the scope tree for the widget with the specified **id**. Widget **id**'s are unique within their defined scope.
