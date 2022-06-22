## Overview

The [`CENTER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) widget centers its child within its parent. If the parent has no constraints, [`CENTER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) will size itself to the first constraints found within the widget tree and center its children within those constraints.

<br/>



#### Table Of Contents

- [Center Attributes](#centerattributes)
- [Usage](#Usage)
  - [Ideals](#ideals)
  - [Restrictions](#restrictions)
- [Examples](#examples) 
  - [fig. a](#figa) 
  - [img. a](#imga) 

<br/>


## Usage
[`CENTER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) is best used to center a single child within its parent.


#### Ideals:
- Used with a single child inside of it, which in turn may contain multiple children.

#### Restrictions:
- If [`CENTER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) wraps multiple children, it will place those children in a stack, causing the children to overlap.
- If there are no constraints imposed by the parent, [`CENTER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) will walk up the tree and use constraints of the closest parent, with the screen size being the highest level.


<br/>
<br/>


## Center Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | String | null   | The id of the container used for databinding. It is inherited from the base ['WIDGET']|


<br/>
<br/>


## Examples

<br/>

An XML example of an [`ICON`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) centered with a [`CARD`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget).

```xml
<TEMPLATE>
    <CARD width="600" height="300" elevation="10" color="blue">
        <CENTER>
            <ICON icon="lens" color="red"/>
        </CENTER>
    </CARD>
</TEMPLATE>
```
###### (*fig. a*)

![Center Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/CENTER-figa.png)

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