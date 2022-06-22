## Overview

The [`TEMPLATE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) widget is the outermost widget that defines your page. The [`TEMPLATE`] places its children in a [`STACK`] by default, and can therefore use [`POSITONED`]. 

<br/>



#### Table Of Contents

- [Overview](#overview)
		- [Table Of Contents](#table-of-contents)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
- To house the internals of a single template.

#### Ideals:
- Any time a template is created.


#### Restrictions:
- The FRAMEWORK widget is ignored when using [`INCLUDE`] and will place its children within the [`INCLUDE`] widgets parent.
- The FRAMEWORK can only be the outer layer, and has direct children like [`HEADER`] and [`FOOTER`]


<br/>
<br/>


## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id  | String   | null   | The Id of the form used for databinding.  | . |
| title | String  | 'false'  | The type of form being used.| |
| version | bool  | false  | If this page will pop an alert if its fields are not filled.| |
| onstart | bool  | false  | If this page will pop an alert if its fields are not filled.| |

<br/>
<br/>


<br/>
<br/>


## Examples
<br/>

```xml

<TEMPLATE onstart="open('searchuser','true')">

    <DATABROKER id="users" autoexecute="false">
		<URL>
			<![CDATA[/api/query/users]]>
		</URL>
	</DATABROKER>
	
    <HEADER minheight="100" maxheight="150">
    ...
    </HEADER>
    <TABLE databroker="users" paged="true" scrollbuttons="true" pad="evenly">
    ...
    </TABLE>
</TEMPLATE>

```
###### (*fig. a*)
A [`FRAMEWORK`] with an Onstart to open a second [`FRAMEWORK`] as a modal.   

<br/>
<br/>

![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/FRAMEWORK-figa.png)
###### (*img. a*)

<br/>
<br/>
<br/>



### Other Widgets You May Find Useful:
- [Locations Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget)
- [Databroker Widget]()
- [Framework Widgets](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Framework-Wrapped-Widgets)
<br/>
<br/>
<br/>