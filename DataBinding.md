Databinding is perhaps the cornerstone of <b>Framework Markup Langauge</b> and one that sets it apart from many of its compiled counterparts. It is used in many instances, from getting and setting data, to changing the appearance and funtion of display widgets.

Bound data is always defined inside of curley braces **{}** along with the <b>id<b> of the wiget and the widget's <b>attribute</b> being bound. This is commonly referred to in FML as ***Dot Notation***.

**Dot Notation** follows a simple syntax grammar → **{scope.id.attribute** *.property1..property2 ... .propertyN* **:offset}**

where

- **scope** (Optional) is the **id** of [scope](./Scope) where the widget can be found. If not supplied, it walks up the scope tree to find the widget in question. This is only used when the widget being bound is outside of the requesting scope or whene the scope is [GLOBAL](./#GlobalScope).
      
- **id** (Required) is the **id** of widget being bound. In cases where the widget is referencing its own properties, you can use the ***this*** qualifier rather than its **id**. To refer to a widgets immediate parent, use ist **id** or the ***parent** qualifier in place of **id**.

- **attribute** (Optional) is the **id** of widget's attribute being bound to. If **attribute** is omitted, it i=defualts to the **value** attribute.
- **property1.property2 ...** (Optional) is used to reference values in a widget **attribute**'s ***json** body.

- **offset** (Optional) is used only when the **attribute** being bound is a ***list***. In these instances, **offset** represents the position in the list. If not supplied it defaults to 0, the first element. 

Binding to **data** in a [data source](./DataSource) uses dot notation to traverse down the JSON tree starting at the defined ***root*** attribute. All data widgets must specify ***id.data*** to reference its data. This can be as simple as ***{id.data***. *property* ***}*** if the *property* is at the ***root***. If, for example, the *property* is 3 levels down from the root in the **json** node tree, the binding might look like ***{id.data.nodeName.nodeName.property}***. We can use this dot notation to traverse nested data structures and retrieve the needed information, or simply narrow down the structure by specifying the ***root*** attribute of the bound [data source](./DataSource).

Unless *scope** is defined, data bindings are restricted to the scope tree in which they are defined. Bindings look up and down the scope tree for the widget with the specified **id**. Widget **id**'s are unique within their defined scope.

## GLOBAL SCOPE

## SYSTEM

| Name            | Type   | Description | 
|-----------------|--------|:-------------:|
| platform        | string | Will return mobile, web or desktop. | 
| version         | int    | Will return the version number. |
| uuid            | string | Will return a unique uuid. |
| connected       | bool   | Will return true/false if connected to a network. |
| year            | int    | Will return the year. |
| month           | int    | Will return the month as an integer. |
| day             | int    | Will return the day. |
| hour            | int    | Will return the hour. |
| minute          | int    | Will return the minute. |
| second          | int    | Will return the second. |
| epoch           | int    | Will return the current epoch |

## CLOCK
| Name            | Type   | Description |
|-----------------|--------|:-------------:|
| year            | int    | Will return the number of years the clock has been ticking for. |
| month           | int    | Will return the number of months the clock has been ticking for. |
| day             | int    | Will return the number of days the clock has been ticking for. |
| hour            | int    | Will return the number of hours the clock has been ticking for. |
| minute          | int    | Will return the number of minutes the clock has been ticking for. |
| second          | int    | Will return the number of seconds the clock has been ticking for. |


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Bound data registers listeners to its source, and therefore will always update the state of the binding and any widget that the binding belongs to in response to a change in value, all in real time. For a more broad overview of databinding, check out [Databinding Basics](./Databinding-Basics).

## Syntax and Style

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Databinding is denoted with `{id.attribute}`, or in the case of outer level bindings, `{SCOPE.id.attribute}`. The structure of the data will always begin with the `id` of the Widget, globally declared [`VAR`](./Var) `id`, `data` or `this` keyword, or [Global Binding Name](./Global-Bindings). Once bound, a binding will infer its own data type such as a string or int based on it's sources value, and can be checked and altered using events.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If the binding is noted as simply `{id}`, the widgets `value` will always be the attribute bound to. If the binding contains the keyword `data` as the first or second term such as `{id.data.attribute}` or `{data.attribute}` (if within an internally scoped widget such as [`LIST`](./List)), the binding will always be referring to a [Datasource](./Datasource) or Data Widget's internal data. Data based widgets can be traversed throughout their tree structure by chaining elements together such as {id.data.element1.element2.element3}.

You can further implement this traversal by using the indexed syntax denoted with `:` if you are accessing repeated elements. For instance, if my table consists of a COUNTRY element which is the root of my data, and within that country is multiple PROVINCE elements, I can display the second province within the country by binding to `{id.data.province:1}`. This also allows for further traversing if each country contains a city, such as `{id.data.province:1.country:4}`. The count will always start at 0 for the first element, and if not specified, the 0th element is what will be displayed.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Due to the presence of [Global Bindings](./Global-Bindings) and Datasource widgets, there is a small list of reserved terms that CANNOT be used as an id for a widget.

## Restricted id's
| Name            | Description | Useage Example|
|-----------------|-------------|:--------:|
| data            | The `data` id is used to denote a widgets `data` attribute. When in tables, the id of the datasource is not required and bindings will begin with {data.}. | {id.data.element} OR {data.element} | 
| SYSTEM          | SYSTEM refers to the Global Bindable elements in the SYSTEM level such as `screenwidth` | {SYSTEM.screenwidth} |
| CLOCK           | CLOCK refers to the Global Bindable elements related to a systems clock that begin to tick once bound to such as `minute`. | {CLOCK.minute}    | 
| USER            | USER refers to the Global Bindable elements related to the current logged in user taken from the JWT such as `username`.  | {USER.username}   | 
| STASH           | STASH refers to the table housing simple stored values created by the user and the `stash()` event. | {STASH.savedname} | 
| TEMPLATE        | TEMPLATE refers to the outer most FML tags and it's attributes. | {TEMPLATE.version} | 
| this            | this refers to a widgets own ID. It is the shorthand for allowing multiple widgets to refer to themselves. | {this.color} |
| GLOBAL          | A developer can declare a VAR, TRIGGER, or Datasource using GLOBAL.xml. | {GLOBAL.id.attribute} |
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
