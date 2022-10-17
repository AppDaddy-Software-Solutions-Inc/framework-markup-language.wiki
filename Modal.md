
### Overview
The `MODAL` widget opens a overlay panel that acts as a 'call-to-action' for the user. 

##### Table of Contents <!-- omit in toc -->
- [Overview](#overview)
    - [Table Of Contents](#table-of-contents)
- [Attributes](#attributes)
- [Examples](#examples)
      - [View](#view)
      - [Model](#model)
  - [Usage](#usage)
- [Restrictions and Caveats](#restrictions-and-caveats)
    - [Parent:](#parent)
    - [Children:](#children)
    - [Ideals:](#ideals)
- [Use Case](#use-case)

### Attributes

| Name   | Type    | Req |
|--------|---------|:---:|
| id     | Int     |  ✔  |

### Examples
###### View
![Modal](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/mdoal.png)

###### Template
```xml
<GRID>
	<MODAL id='m1'>
		<TEXT>Do you wish to Quit?</TEXT>
		<BUTTON title='Yes' action="quit"/>
	</MODAL>
```
```xml
		<BUTTON action='show?modal=m1' title='open' color='orange' type='raised'/>
```
```xml
</GRID>
```

#### Usage
Put your `MODAL` model with an `id` attribute as a direct child of a `Framework` parent widget then in any ancestor you can show the `MODAL` overlay by calling the action `show?modal=<model_id_here>`

### Restrictions and Caveats 

> The `MODAL` element must be a child of a `Framework` widget but can be opened lower in the ancestor tree

##### Parent:
`Framework` children widgets 
(Browser / Canvas / Chart / Form / Grid / List / Map / Menu)

##### Children:
Any

##### Ideals:
* Best usage is when you need to provoke a 'call-to-action' from the user as it overlays the view.
* Avoid interrupting the flow of the app with a modal if you could create the same view inline

### Use Case
* When prompting for a crucial input from the user to continue
