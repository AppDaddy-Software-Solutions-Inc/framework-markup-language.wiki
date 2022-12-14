## Overview

Databinding in FML is the key component to its functional capabilities. Data can be bound to from any source, including [Global Bindings](./Global-Bindings), [Widget](./Widget) attributes, Datasource widgets from both hardware devices such as [`NFC`](./NFC), [Barcode reads and OCR Data](./Camera), HTTP sources such as a [`GET`](./GET) call and more. 

Databinding is denoted using the {} syntax and the value replacement happens when a [Template](./Template) is first deseriealised before the widgets are rendered, and the value of the binding is manipulated or changed based on its listeners. The order of replacement is: First, passed in bindings using the URL will be replaced, this allows for bindings to be nested two deep, with the deepest being the passed in binding. Second bindings within the template and Global Bindings will be replaced, third, datasources will be replaced.

Bound data registers listeners to its source, and therefore will always update the state of the binding and any widget that the binding belongs to in response to a change in value, all in real time. For a more broad overview of databinding, check out [Databinding Basics](./Databinding-Basics).

## Syntax and Style

Databinding is denoted with `{id.attribute}`. The structure of the data will always begin with the `id` of the Widget, globally declared [`VAR`](./Var) `id`, `data` or `this` keyword, or [Global Binding Name](./Global-Bindings). Once bound, a binding will infer its own data type such as a string or int based on it's sources value.

If the binding is noted as simply `{id}`, the widgets `value` will always be the attribute bound to. If the binding contains the keyword `data` as the first or second term such as `{id.data.attribute}` or `{data.attribute}` (if within an internally scoped widget such as [`LIST`](./List)), the binding will always be referring to a [Datasource](./Datasource) or Data Widget's internal data. Data based widgets can be traversed throughout their tree structure by chaining elements together such as {id.data.element1.element2.element3}.

Due to the presence of [Global Bindings](./Global-Bindings) and Datasource widgets, there is a small list of reserved terms that CANNOT be used as an id for a widget.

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

## Widget Attributes and the `this` Keyword

The most common type of binding to both

## Global Binding and Declaration

## Datasource Binding
-binding to nested datasources
-binding to nested Data



## Data and Scoped Widgets

## Passing Bindings
Bindings and datasources can be passed effectively through urls in both an [INCLUDE](./Include) `url` and open('url') event. Parameters can be passed using the parameter syntax url?name=value, which can be chained together using `&` or `&amp;` depending if `CDATA` is used. It is important to note  Once passed, the bindings from the url will be 
-Nested Bindings within urls
Because passed in bindings via a url are replaced before any other bindings, we can effectively nest bindings
```xml
<VAR id="anID{passedinbinding}" value="theID"/>
<TEXT value="{anID{passedinbinding}}" style="h3" color="#7c7c7c"/>
```


-Creating DATA
-Troubleshooting bindings