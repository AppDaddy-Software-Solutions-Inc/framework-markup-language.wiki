Databinding is perhaps the cornerstone of <b>Framework Markup Langauge</b> and one that sets it apart from many of its compiled counterparts. It is used in many instances, from getting and setting data, to changing the appearance and funtion of display widgets.

Bound data is always defined inside of curley braces **{}** along with the <b>id<b> of the wiget and the widget's <b>attribute</b> being bound. This is commonly referred to in FML as ***Dot Notation***.

**Dot Notation** follows a simple syntax grammar → **{scope.id.attribute** *.property1..property2 ... .propertyN* **:offset}**

where

- **scope** (Optional) is the **id** of [scope](./Scope) where the widget can be found. If not supplied, it walks up the scope tree to find the widget in question. This is only used when the wiget being boiund is outside of the requesting scope.
      
- **id** (Required) is the **id** of widget being bound. In cases where the widget is referencing its own properties, you can use the ***this*** qualifier rather than its **id**. To refer to a widgets immediate parent, use ist **id** or the ***parent** qualifier in place of **id**.
- **attribute** (Optional) is the **id** of widget's attribute being bound to. If **attribute** is omitted, it i=defualts to the **value** attribute.
- **property1.property2 ...** (Optional) is used to reference values in a widget **attribute**'s ***json** body.
- **offset** (Optional) is used only when the **attribute** being bound is a ***list***. In these instances, **offset** represents the position in the list. If not supplied it defaults to 0, the first element. 

The format of calling any widget in FML is `{widget.property}`. If a widget has an id attribute of `id="obj1"` one can bind to this widget by id: `{obj1}`, by default this binding returns obj1's value attribute (this is the same as using `{obj1.value}`). If an attribute or property exists on that widget, call it using the `.property` suffix. Some WIDGETS can have hidden properties that return a set value, such as FORMID.dirty returning 'true' or 'false' based on the dirty flag.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A widget can also bind to itself within its own attributes using the `{this}` keyword. A widget does not need to be given an ID to use the `this` keyword, as one is assigned dynamically if not supplied. This allows a user to create a widget that refers to itself with less room for error and more repeatability. A user can also refer to a widgets self using its own id.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Databinding to `DATA` base widgets can be done via XML or JSON return structure, and accessed using dot notation to traverse down the tree starting at the specified `root`. All data widgets must specify `id.data.` before referencing a data node. This allows for the user to immediately differentiate the source of a binding, as well as eliminate overlap between widget properties and data element names. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Referencing data can be as simple as {id.data.element} if the required data is at the specified `root` of your datatable. If an element is 3 levels deep in a tree from the root, the data can be bound to using {id.data.node.node.node}, with `node` being the element name of each xml node. We can use this dot notation to traverse nested data structures and retrieve the needed information, or simply narrow down the structure by specifying the `root` on the `DATA` widget, which can also be dot notation.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Databindings can only be made within a scope, they will look up and down the widget tree for the nearest ancestor to bind to within their local FRAMEWORK. If they do not find something to bind to they will listen as long as they are alive for the ancestor with the correct id to exist. To bind to another scope such as the SYSTEM, APP, GLOBAL, or CONFIG levels, you must prefix the binding with one of the Global Binding Prefixes or scoped widget ids. This is in the form of {SCOPE.id.attribute}.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Databinding has a few restrictions on top of the scope. One of which is that ids must be unique within their defined scope in order to bind properly. This includes instantiated id's passed in using the `url` and `open()` event, as well as global widgets set up using the GLOBAL.xml file. The second main restriction of databinding is that it can only listen for changes to attributes that are bindable. Almost all attributes are bindable, unless otherwise specified.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Databinding mixed with a GET and an iterable WIDGET can also populate a widget, or reproduce multiple prototype WIDGETS from a set of data such as TABLE or LIST.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The connection DATABINDING creates to combine any bindable widget attributes to data is what allows real-time dynamic user interfaces to be possible from templates. Ex: Bind to a GET populating a TABLE, which has a binding on the selected row property to display more information in a FORM.

## Usage
Databinding is used to miniplate the UI and associated data.

#### Ideals:
- To manipulate data in conjunction with EVENTS.
- To populate a widget or multiple widgets.

#### Restrictions:
- Databinding to objects can only be found within their defined scopes.
- Object ids within a scope must be unique.
- Only bindable attributes will update state when bound to or modified (most attributes are bindable).

## Examples

```xml

<TEXT id="text1" value="Success"/>
<TEXT value="{text1}"/>
```
###### (*fig. b*)

Two TEXT widgets reflecting their values.

```xml
<FML>
    <BOX id="card1" width="600" height="300" elevation="10" padding="50" color="blue">
       <BUTTON onclick="card1.color.set('green')">
    </BOX>
</FML>
```
###### (*fig. b*)

Using a SET EVENT to manipulate the color of a card.

## Other Widgets You May Find Useful:
- [DataSource](./DataSource)


[`Global Bindings`](./Global-Bindings) are system wide bindables that are returned in any widgets scope. [`SYSTEM.`] [`USER.`] [`STASH`] [`GLOBAL`] and [`CLOCK.`] are used to access these bindings. 

#### Table of Contents <!-- omit in toc -->

- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [SYSTEM Types](#system-types)
- [CLOCK Types](#clock-types)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
To access variables defined by the software.

#### Ideals:
- `SYSTEM.binding` returns the system variables.
- `CLOCK.binding` returns a created clock variable, outside of the system time.
- `USER.binding` returns the user record variables, which are mapped from the API's returned document.
- `TEMPLATE.attribute` returns the outer [`TEMPLATE`](./Template) `<FML>` tags' attributes without the need to use the ID's.

#### Restrictions:
- `USER.` are custom mapped vars and can contain whatever the developer has specified. 
- `GLOBAL.` are custom mapped widgets in the global.xml file in the root and can contain whatever the developer has specified. 
- `STASH.` are custom mapped key value pairs set using the stash() event, and can contain whatever the developer has specified. 
- `CLOCK.` only ticks if it is being listened for by a binding or other widget.

## SYSTEM Types
| Name            | Type   | Description | 
|-----------------|--------|:-------------:|
| platform | string | Will return mobile, web or desktop. | 
| version | int  | Will return the version number. |
| uuid  | string | Will return a unique uuid. |
| connected | bool | Will return true/false if connected to a network. |
| year  | int | Will return the year. |
| month | int  | Will return the month as an integer. |
| day | int | Will return the day. |
| hour | int | Will return the hour. |
| minute | int | Will return the minute. |
| second | int   | Will return the second. |
| epoch| int   | Will return the current epoch |

## CLOCK Types (*untested)
| Name            | Type   | Description |
|-----------------|--------|:-------------:|
| year  | int | Will return the number of years the clock has been ticking for. |
| month | int  | Will return the number of months the clock has been ticking for. |
| day | int | Will return the number of days the clock has been ticking for. |
| hour | int | Will return the number of hours the clock has been ticking for. |
| minute | int | Will return the number of minutes the clock has been ticking for. |
| second | int   | Will return the number of seconds the clock has been ticking for. |

## Examples

```xml

<VAR id="test" value="{SYSTEM.platform}">

```
###### (*fig. a*)
Will return the platform the software is running on.   

## Other Widgets You May Find Useful:
- [Location](./Location)
- [Datasources](./Datasources)

## Overview

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Databinding in FML is the key component to its functional capabilities. Data can be bound to from any source, including [Global Bindings](./Global-Bindings), [Widget](./Widget) attributes, Datasource widgets from both hardware devices such as [`NFC`](./NFC), [Barcode reads and OCR Data](./Camera), HTTP sources such as a [`GET`](./GET) call and more. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Databinding is denoted using the `{}` syntax and the value replacement happens when a [Template](./Template) is first deseriealised before the widgets are rendered, and the value of the binding is manipulated or changed based on its listeners. The order of replacement is: First, passed in bindings using the URL of the template will be replaced. Second, bindings within the template and Global Bindings will be replaced, and finally based on their `success`, datasources will be replaced.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Bound data registers listeners to its source, and therefore will always update the state of the binding and any widget that the binding belongs to in response to a change in value, all in real time. For a more broad overview of databinding, check out [Databinding Basics](./Databinding-Basics).

## Syntax and Style

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Databinding is denoted with `{id.attribute}`, or in the case of outer level bindings, `{SCOPE.id.attribute}`. The structure of the data will always begin with the `id` of the Widget, globally declared [`VAR`](./Var) `id`, `data` or `this` keyword, or [Global Binding Name](./Global-Bindings). Once bound, a binding will infer its own data type such as a string or int based on it's sources value, and can be checked and altered using events.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If the binding is noted as simply `{id}`, the widgets `value` will always be the attribute bound to. If the binding contains the keyword `data` as the first or second term such as `{id.data.attribute}` or `{data.attribute}` (if within an internally scoped widget such as [`LIST`](./List)), the binding will always be referring to a [Datasource](./Datasource) or Data Widget's internal data. Data based widgets can be traversed throughout their tree structure by chaining elements together such as {id.data.element1.element2.element3}.

You can further implement this traversal by using the indexed syntax denoted with `:` if you are accessing repeated elements. For instance, if my table consists of a COUNTRY element which is the root of my data, and within that country is multiple PROVINCE elements, I can display the second province within the country by binding to `{id.data.province:1}`. This also allows for further traversing if each country contains a city, such as `{id.data.province:1.country:4}`. The count will always start at 0 for the first element, and if not specified, the 0th element is what will be displayed.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Due to the presence of [Global Bindings](./Global-Bindings) and Datasource widgets, there is a small list of reserved terms that CANNOT be used as an id for a widget.

## Restricted id's
| Name            | Description | Useage Example|
|-----------------|-------------|:--------:|
| data | The `data` id is used to denote a widgets `data` attribute. When in tables, the id of the datasource is not required and bindings will begin with {data.}. | {id.data.element} OR {data.element} | 
| SYSTEM | SYSTEM refers to the Global Bindable elements in the SYSTEM level such as `screenwidth` | {SYSTEM.screenwidth} |
| CLOCK | CLOCK refers to the Global Bindable elements related to a systems clock that begin to tick once bound to such as `minute`. | {CLOCK.minute} | 
| USER | USER refers to the Global Bindable elements related to the current logged in user taken from the JWT such as `username`.  | {USER.username} | 
| STASH| STASH refers to the table housing simple stored values created by the user and the `stash()` event. | {STASH.savedname} | 
| TEMPLATE | TEMPLATE refers to the outer most FML tags and it's attributes. | {TEMPLATE.version} | 
| this | this refers to a widgets own ID. It is the shorthand for allowing multiple widgets to refer to themselves. | {this.color} |
| GLOBAL | A developer can declare a VAR, TRIGGER, or Datasource using GLOBAL.xml. | {GLOBAL.id.attribute} |
| \~any passed in id\~ | A developer can pass values to templates using the url of the template. Therefore care must be taken NOT to use these passed in id's anywhere within the subsequent template to avoid confusion. **It is recommended that passed in id's start with a single underscore.** | {_passedid.value} or {_passedbroker.data.element} |


## Eval and Event Syntax

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Events](./Event) and [Evals](./Eval) are the heart of the capacity for data and UI to be manipulated within `FML`. When bindings are within [Evals](./Eval), the string will be evaluated any time a binding is initialised or changes within the eval, unless it is in an event attribute such as `onclick`. If a binding is in an event or event attribute, the string will be evaluated only when the event is triggered, which will be dependent on the widgets attribute. A binding within an event or eval must never be surrounded by quotes  ~'{binding}'~, as every binding infers its own type. Whereas hardcoded strings _will_ be surrounded by single quotes such as `true ? 'red' : {colorbinding}`.

```xml

```

## Widget Attributes, the `data`, `parent`, `child` and `this` Keywords

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Binding to a widgets attribute is done through the `{id.attribute}` binding syntax. When a widget is created, if an `id` is not specified, it will generate its own unique random id. These widgets can be referred to by id or by using the keyword `this` in place of the id. Like `{id}`, `{this}` will replace the binding with the `value` of the widget unless preceded by an attribute. The `{parent}` and `{child}` keyword as of version 3.0.0 will do this as well, but the value will be that of the parent of the widget using the keyword. Using this and parent allows for widgets do change their `color`, `size`, `error`, etc without the error prone method of repeating individual id's, or parent id's throughout the widget tree. When a widget contains a data attribute, such as GET, INPUT, or DETECTOR, anything within this data packet is referred to using `{id.data.element}` and can be drilled down into if nested by appending `.elementname}` to the binding.

```xml
``` 

## Global Binding and Declaration

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Global widgets can be created using the GLOBAL.xml config file, and referenced with the prefix `GLOBAL.`. Other global bindings can also exist from preset names, such as `SYSTEM` or `USER` as discussed in [Global Bindings](./Global-Bindings). 

```xml
``` 

## Datasource Binding
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Datasources can be created and bound to using the `data` keyword. If you are binding from within widgets that do not take in a data source to create elements such as SELECT, TABLE and LIST, no id. is required infront of the data keyword as the id. will automatically be that of the datasource and its index for the created OPTION, ITEM or CELL. In the case of binding to a datasource outside of these widgets, the id of the source will be required in the form of `{id.data.element}`.

As noted in the Syntax section, Data can be both traversed by appending `.element` and bound to positionally if it is a repeating element using the index notation `:` after the data or element call. These can be mixed and matched to effectively bind to any element within a data structure such as `{id.data:2.element:3.subelement}`, with the initial traversal starting at the `root` element as specified on the datasources attribute.

Datasources can be accessed and manipulated globally if declared withing GLOBAL.xml.

```xml
```



## Data and Scoped Widgets


## Passing Bindings
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Bindings and datasources can be passed effectively through urls in both an [INCLUDE](./Include) `url` and open('url') event. Parameters can be passed using the parameter syntax url?name=value, which can be chained together using `&` or `&amp;` depending if `CDATA` is used. It is important to note  Once passed, the bindings from the url will be .

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data can be bound to the 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Because passed in bindings via a url are replaced before any other bindings, we can effectively nest bindings two levels deep **only if the second, deepest level is a passed in binding.** Please note that nesting bindings is an experimental feature and may not be deprecated without warning.

**Though not enforced, it is best practice that passed bindings and datasources be named using the single underscore `_id` prefix as a best practice.**

```xml
```


