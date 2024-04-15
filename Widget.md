## Widget

`Widget` is an inherited class and cannot be created directly in markup.

This is the base class for all widgets. Every widget has the ability to utilize bindings and attributes from the base widget, though the base widget is not a widget used in your templates. The base widget uses the ID as its main attribute, which allows for the widget to be bound to, acted on by events, and referenced directly. Widgets without an ID will be bindable through references such as {this}, {parent}, and {child}

The attributes of a widget are bindables that return a value based on the {id.property}. Properties can be referenced using {this.property} if binding within a widgets own property or {parent.property} which refers to the immediate parent. Properties such as 'parent' will return the id of the widgets parent, giving access to that widgets bindings without directly referencing its id.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| id              | string |         | The id of the widget used for [binding data](./Databinding-Basics) 
| debug           | bool   |  false  | Turns debugging on/off for the specified widget
| scope           | bool   |  false  | Some widgets like a list items, table rows, pager pages etc, are scoped created in their own scope. By specifying a scope="name" (where name is the name of the scope), the widgets children will all be scoped seperately. See [Scope Basics](./Scope-Basics) 

## Methods
| Name            | Description |
|-----------------|-------------|
| set(value, property="value") | Set the value of the property specified. If property is not specified, it is assumed to be "value"  |
| addchild(markup) | Parses the passed FML markup, renders the children and adds them to the widgets child list  |
| removechild(index) | Removes the child at the specified index. Index 0 is the first child. If index is not specified, the last child is removed. |
| removechildren() | Clears the widgets child list  |
| replacechild(markup) | parses the passed markup, renders the FML child and adds it to the widgets child list  |
| replacechildren(markup) | parses the passed markup, renders the FML child and adds it to the widgets child list  |
| removewidget(markup) | parses the passed markup, renders the FML child and adds it to the widgets child list  |
| replacewidget(markup) | parses the passed markup, renders the FML child and adds it to the widgets child list  |


### Other Links You May Find Useful:
- [Main Template Page](./FML)
- [Data Binding](./Databinding-Basics)
- [Scope Basics](./Scope-Basics)
- [Data Sources](./Datasource)
- [Viewable Widgets](./ViewableWidget)
