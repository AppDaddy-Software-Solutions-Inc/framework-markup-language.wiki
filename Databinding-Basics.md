## Overview

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Databinding is the most powerful and comprehensive feature of [Flutter Markup Language](https://fml.dev). Databinding can be used to do almost anything, from manipulating data returned from an API, to changing the appearance of a page while a user interacts with it.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Databinding uses a combination of bindable ATTRIBUTES/Properties, with the most important attribute being 'id', returned data, and bindings denoted using `{}`. The format of calling any widget in FML is `{widget.property}`. If a widget has an id attribute of `id="obj1"` one can bind to this widget by id: `{obj1}`, by default this binding returns obj1's value attribute (this is the same as using `{obj1.value}`). If an attribute or property exists on that widget, call it using the `.property` suffix. Some WIDGETS can have hidden properties that return a set value, such as FORMID.dirty returning 'true' or 'false' based on the dirty flag.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A widget can also bind to itself within its own attributes using the `{this}` keyword. A widget does not need to be given an ID to use the `this` keyword, as one is assigned dynamically if not supplied. This allows a user to create a widget that refers to itself with less room for error and more repeatability. A user can also refer to a widgets self using its own id.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Databinding to `DATA` base widgets can be done via XML or JSON return structure, and accessed using dot notation to traverse down the tree starting at the specified `root`. All data widgets must specify `id.data.` before referencing a data node. This allows for the user to immediately differentiate the source of a binding, as well as eliminate overlap between widget properties and data element names. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Referencing data can be as simple as {id.data.element} if the required data is at the specified `root` of your datatable. If an element is 3 levels deep in a tree from the root, the data can be bound to using {id.data.node.node.node}, with `node` being the element name of each xml node. We can use this dot notation to traverse nested data structures and retrieve the needed information, or simply narrow down the structure by specifying the `root` on the `DATA` widget, which can also be dot notation.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Databindings can only be made within a scope, they will look up and down the widget tree for the nearest ancestor to bind to within their local FRAMEWORK. If they do not find something to bind to they will listen as long as they are alive for the ancestor with the correct id to exist.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Databinding has a few restrictions on top of the scope. One of which is that ids must be unique within their defined scope in order to bind properly. This includes instantiated id's passed in using the `url` and `open()` event, as well as global variables set up using the `set('varname', 'true')` event. The second main restriction of databinding is that it can only listen for changes to attributes that are bindable. Almost all attributes are bindable, unless otherwise specified.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Databinding mixed with a GET and an iterable WIDGET can also populate a widget, or reproduce multiple prototype WIDGETS from a set of data such as TABLE or LIST.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The connection DATABINDING creates to combine any bindable widget attributes to data is what allows real-time dynamic user interfaces to be possible from templates. Ex: Bind to a GET populating a TABLE, which has a binding on the selected row property to display more information in a FORM.

<br/>



#### Table Of Contents

- [Usage](#Usage)
  - [Ideals](#ideals)
  - [Restrictions](#restrictions)
- [Examples](#examples) 
  - [fig. a](#figa) 
  - [fig. b](#figb)

<br/>


## Usage
Databinding is used to miniplate the UI and associated data.


#### Ideals:
- To manipulate data in conjunction with EVENTS.
- To populate a widget or multiple widgets.

#### Restrictions:
- Databinding to objects can only be found within their defined scopes.
- Object ids within a scope must be unique.
- Only bindable attributes will update state when bound to or modified (most attributes are bindable).


<br/>
<br/>


## Examples
<br/>

```xml

<TEXT id="text1" value="Success"/>
<TEXT value="{text1}"/>
```
###### (*fig. b*)

Two TEXT widgets reflecting their values.

<br/>
<br/>


```xml
<FML>
    <BOX id="card1" width="600" height="300" elevation="10" padding="50" color="blue">
       <BUTTON onclick="card1.set('green', 'color')">
    </BOX>
</FML>
```
###### (*fig. b*)

Using a SET EVENT to manipulate the color of a card.

<br/>
<br/>

<br/>



### Other Widgets You May Find Useful:
- [List Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/List)
- [Form Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Form)
- [Databroker Widget]()
- [Framework Widgets](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Framework-Wrapped-Widgets)
<br/>
<br/>
<br/>