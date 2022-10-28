## Overview

The [`ANIMATION`](./Animation) widget adds animations/transitions to children.
> *Currently FML only has transitions implemented

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
  - [Other Widget(s) You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
Animation 

#### Ideals:
- 

#### Restrictions:
- 

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id    | string   | null     | The id of the widget used for databinding. | ✔️ |
| visible | bool  | true  | Whether or not you can click the link. | |
| type | string  | null  | The animation/transition type | ✔️ |
| repeat | int  | 1 | How many times to loop the animation | |
| reverse | bool  | false  | Play animation in reverse | |
| from | double  | 0  | Start value, min 0, max 1| |
| to | double  | 1  | End value, max 1 min 0 | |
| transition | string  | null  | The animation transition curve | |
| duration | int(ms)  | 1000  | The duration an animation has to complete in milliseconds | |
| autoplay | bool  | false  | Start animation on page load | |

## Examples

```xml
<FML>

</FML>
```
![Animation](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/animations.gif)

### Other Widget(s) You May Find Useful:
- [Events](./Event)

