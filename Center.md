## Overview

The [`CENTER`](./Center) widget centers its child within its parent. If the parent has no constraints, [`CENTER`](./Center) will size itself to the first constraints found within the widget tree and center its children within those constraints.

<br/>



#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Center Attributes](#center-attributes)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
  - [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
[`CENTER`](./Center) is best used to center a single child within its parent.


#### Ideals:
- Used with a single child inside of it, which in turn may contain multiple children.

#### Restrictions:
- If [`CENTER`](./Center) wraps multiple children, it will place those children in a stack, causing the children to overlap.
- If there are no constraints imposed by the parent, [`CENTER`](./Center) will walk up the tree and use constraints of the closest parent, with the screen size being the highest level.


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

An XML example of an [`ICON`](./Icon) centered with a [`CARD`](./Card).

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
- [Location](./Location)
- [Databrokers](./Databrokers)
<br/>
<br/>
<br/>