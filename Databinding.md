## Overview

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Databinding in FML is the key component to its functional capabilities. Data can be bound to from any source, including [Global Bindings](./Global-Bindings), [Widget](./Widget) attributes, Datasource widgets from both hardware devices such as [`NFC`](./NFC), [Barcode reads and OCR Data](./Camera), HTTP sources such as a [`GET`](./GET) call and more. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Databinding is denoted using the `{}` syntax and the value replacement happens when a [Template](./Template) is first deseriealised before the widgets are rendered, and the value of the binding is manipulated or changed based on its listeners. The order of replacement is: First, passed in bindings using the URL of the template will be replaced. Second, bindings within the template and Global Bindings will be replaced, and finally based on their `success`, datasources will be replaced.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Bound data registers listeners to its source, and therefore will always update the state of the binding and any widget that the binding belongs to in response to a change in value, all in real time. For a more broad overview of databinding, check out [Databinding Basics](./Databinding-Basics).

## Syntax and Style

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Databinding is denoted with `{id.attribute}`. The structure of the data will always begin with the `id` of the Widget, globally declared [`VAR`](./Var) `id`, `data` or `this` keyword, or [Global Binding Name](./Global-Bindings). Once bound, a binding will infer its own data type such as a string or int based on it's sources value.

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
| \~any globally declared id\~ | A developer can declare a VAR or Datasource globally. Therefore care must be taken NOT to use these id's anywhere within the app to avoid confusion. **It is recommended that global id's start with a double underscore.** | {__globalbroker.data.element} |
| \~any passed in id\~ | A developer can pass values to templates using the url of the template. Therefore care must be taken NOT to use these passed in id's anywhere within the subsequent template to avoid confusion. **It is recommended that passed in id's start with a single underscore.** | {_passedid.value} or {_passedbroker.data.element} |


## Eval and Event Syntax

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Events](./Event) and [Evals](./Eval) are the heart of the capacity for data and UI to be manipulated within `FML`. When bindings are within [Evals](./Eval), the string will be evaluated any time a binding is initialised or changes within the eval, unless it is in an event attribute such as `onclick`. If a binding is in an event or event attribute, the string will be evaluated only when the event is triggered, which will be dependent on the widgets attribute. A binding within an event or eval must never be surrounded by quotes  ~'{binding}'~, as every binding infers its own type. Whereas hardcoded strings _will_ be surrounded by single quotes such as `true ? 'red' : {colorbinding}`.

```xml

```

## Widget Attributes and the `this` Keyword

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Binding to a widgets attribute is done through the `{id.attribute}` binding syntax. When a widget is created, if an `id` is not specified, it will generate its own unique random id. These widgets can be referred to by id or by using the keyword `this` in place of the id. Like `{id}`, `{this}` will replace the binding with the `value` of the widget unless preceded by an attribute. Using this allows for widgets do change their `color`, `size`, `error`, etc without the error prone method of repeating individual id's throughout the widget. When a widget contains a data attribute, such as GET, INPUT, or DETECTOR, anything within this data packet is referred to using `{id.data.element}` and can be drilled down into if nested by appending `.elementname}` to the binding.

```xml
``` 

## Global Binding and Declaration

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Global bindings can be created from a few instances. The first is from an existing table, such as `SYSTEM` or `USER` as discussed in [Global Bindings](./Global-Bindings). The second is through setting the attribute of a Datasource `global="true"`, and the third is calling a set('value', 'attribute', `global`) event, with the `global` parameter being true. 

**Though not enforced, it is best practice that globally declared [vars](./Variable) or Datasources be named using the double underscore `__id` prefix as a best practice.**

```xml
``` 

## Datasource Binding
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Datasources can be created and bound to using the `data` keyword. If you are binding from within widgets that do not take in a data source to create elements such as SELECT, TABLE and LIST, no id. is required infront of the data keyword as the id. will automatically be that of the datasource and its index for the created OPTION, ITEM or CELL. In the case of binding to a datasource outside of these widgets, the id of the source will be required in the form of `{id.data.element}`.

As noted in the Syntax section, Data can be both traversed by appending `.element` and bound to positionally if it is a repeating element using the index notation `:` after the data or element call. These can be mixed and matched to effectively bind to any element within a data structure such as `{id.data:2.element:3.subelement}`, with the initial traversal starting at the `root` element as specified on the datasources attribute.

```xml
```



## Data and Scoped Widgets


## Passing Bindings
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Bindings and datasources can be passed effectively through urls in both an [INCLUDE](./Include) `url` and open('url') event. Parameters can be passed using the parameter syntax url?name=value, which can be chained together using `&` or `&amp;` depending if `CDATA` is used. It is important to note  Once passed, the bindings from the url will be .

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data can be bound to the 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Because passed in bindings via a url are replaced before any other bindings, we can effectively nest bindings two levels deep **only if the second, deepest level is a passed in binding.** Please note that nesting bindings is an experimental feature and may not be deprecated without warning.

**Though not enforced, it is best practice that passed bindings and datasources be named using the single underscore `_id` prefix as a best practice.**

```xml
<VAR id="anID{_passedinbinding}" value="theID"/>
<TEXT value="{anID{_passedinbinding}}" style="h3" color="#7c7c7c"/>
```
