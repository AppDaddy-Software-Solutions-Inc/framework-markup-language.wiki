A widget's ***scope*** is analogous to a variable's scope in any standard programming language. If a variable by the same name, in this case by the same ***id***, is defined locally, that variable takes precedence over a variable by the same name defined at a higher level in the ***scope hierarchy***.

Scope is an important concept and is used extensively in [data binding](./Databinding). A widgets ***id*** must be unique within the scope in which it is defined. When a widget is referenced by its ***id**, the system only looks ***up*** the scope ***scope hierarchy*** to find it. The only exception to this rule is if the scope's id is used as part of the [binding](./Databinding) syntax.

## Scope Heirarchy

The ***scope heirarchy*** is made up of both system and user defined scope as shown in the following diagram:

### SYSTEM

Sstem level scope values are typically referenced using **SYSTEM**.*attribute* 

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

## APPLICATION

## USER

## STASH