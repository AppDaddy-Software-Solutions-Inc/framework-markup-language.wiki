Databinding is perhaps the cornerstone of <b>Framework Markup Langauge</b> and one that sets it apart from many of its compiled counterparts. It is used in many instances, from getting and setting data, to changing the appearance and funtion of display widgets.

Bound data is always defined inside of curley braces **{}** along with the <b>id<b> of the wiget and the widget's <b>attribute</b> being bound. This is commonly referred to in FML as ***Dot Notation***.

**Dot Notation** follows a simple syntax grammar → **{scope.id.attribute** *.property1..property2 ... .propertyN* **:offset}**

where

- **scope** (Optional) is the **id** of the widgets [scope](./Scope) being bound.  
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

