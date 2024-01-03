## Overview  <!-- omit in toc -->
The base widget's attributes are given to all widgets. Every widget has the ability to utilize bindings and attributes from the base widget, though the base widget is not a widget used in your templates. The base widget uses the ID as its main attribute, which allows for the widget to be bound to, acted on by events, and referenced directly. Widgets without an ID will be bindable through references such as {this}, {parent}, and {child}

## Attributes
| Name    | Type   | Req | Default          | Description                                                                   |
|---------|--------|:---:|------------------|-------------------------------------------------------------------------------|
| id      | string |  ✔ | UUID | The id of the widget used for [Databinding](./Databinding-Basics). 

The properties of a widgets are bindables that return a value based on the {id.property}. Properties can be referenced using {this.property} if binding within a widgets own property. Properties such as 'parent' will return the id of the widgets parent, giving access to that widgets bindings without directly referencing its id.

## Properties
| Name    | Type   | Description                                                                   |
|---------|--------|-------------------------------------------------------------------------------|
| parent | string | The id of the widgets parent. 
| child | string | The id of the widgets child. 

### Other Links You May Find Useful:
- [Databinding](./Databinding-Basics)
- [Decorated Widgets](./DecoratedWidget)
- [Visible Widgets](./VisibleWidget)
- [Form Fields](./FormField)
