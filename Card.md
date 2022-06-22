### Card Deprecated
#### Please use [`BOX`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Box) with the elevated property.

## Overview

The [`CARD`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Card) widget returns a raised [`CARD`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Card) with rounded corners. The [`CARD`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Card) sizes to its children by default when not given constraints.

<br/>



#### Table Of Contents

- [Card Attributes](#cardattributes)
- [Usage](#Usage)
  - [Ideals](#ideals)
  - [Restrictions](#restrictions)
- [Examples](#examples) 
  - [fig. a](#figa) 
  - [img. a](#imga) 
  - [fig. b](#figb)
  - [img. b](#imgb) 

<br/>


## Usage
The [`CARD`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) is best used to hold children widgets in a stylized manner.


#### Ideals:
- Used to organize multiple inputs, text, or groups of related children.

#### Restrictions:
- If a border is not desired, consider using [`CONTAINER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget).


<br/>
<br/>


## Card Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | String | null   | The id of the container used for data-binding. |
| padding         | Int    | null   | The padding on the interior of the card around its children. |
| elevation       | Int    | 1   | The elevation/shadow of the card. |
| visible         | Bool   | true   | Sets the visibility of the card. |
| color           | String | white   | The color of the card. |
| width           | Int / %   | null   | The width of the card. |
| height          | Int / %   | null   | The height of the card. |

<br/>
<br/>


## Examples
<br/>
An XML example of a card with [`INPUT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget) as a child.

```xml

<TEMPLATE>
    <CARD width="600" height="300" elevation="10" padding="50" color="blue">
        <INPUT hint="TESTTESTTEST" width="600"/>
    </CARD>
</TEMPLATE>
```
###### (*fig. a*)

![Card Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/CARD-figa.png)
###### (*img. a*)

Default behavior of ['CARD'](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Attachment-Widget).

```xml

<TEMPLATE>
<CARD>
<INPUT hint="TESTTESTTEST"/>
</CARD>
</TEMPLATE>

```
###### (*fig. b*)

![Card Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/CARD-figb.png)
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