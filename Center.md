## Overview

The [`CENTER`](./Center) widget centers its child within its parent. If the parent has no constraints, [`CENTER`](./Center) will size itself to the first constraints found within the widget tree and center its children within those constraints.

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

## Usage
[`CENTER`](./Center) is best used to center a single child within its parent.

#### Ideals:
- Used with a single child inside of it, which in turn may contain multiple children.

#### Restrictions:
- If [`CENTER`](./Center) wraps multiple children, it will place those children in a stack, causing the children to overlap.
- If there are no constraints imposed by the parent, [`CENTER`](./Center) will walk up the tree and use constraints of the closest parent, with the screen size being the highest level.
- If a widget has siblings, consider using the `center` attribute on [`BOX`](./Box), `ROW`(./Row) or `COLUMN`(./Column).

## Center Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | string | null   | The id of the container used for databinding. It is inherited from the base ['WIDGET']|
| visible             | bool| true | If the widget is visible. It is inherited from the base ['WIDGET']|

## Examples

###### (*fig. a*)
An XML example of an [`ICON`](./Icon) centered with a [`BOX`](./Box).

```xml
<FML>
    <BOX width="300" height="500" elevation="10" color="blue">
        <CENTER>
            <ICON icon="lens" color="red"/>
        </CENTER>
    </BOX>
</FML>
```

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/center-example1.xml?title=Center&nbsp;Example1)

###### (*img. a*)
![Center Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/CENTER-figa.png)


## Other Widgets You May Find Useful:
- [Layout Basics](./Layout-Basics)
- [BOX](./Box)
- [COLUMN](./Column)
- [ROW](./Row)
- [STACK](./Stack)


