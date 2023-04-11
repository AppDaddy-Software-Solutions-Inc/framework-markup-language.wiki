## Overview

The [`SCALE`](./Scale-Animation) widget allows a user to animate between scales of a widget and its children by a factor of its original size. To animate the size of a widget without affecting its children, or independantly in the x and y dimensions, see [SIZE](./Size-Animation).

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes :: BaseWidget (inherited attributes)](#attributes--basewidget-inherited-attributes)
- [Methods](#methods)
  - [Transition Types](#transition-types)
  - [Transition Curves](#transition-curves)
- [Examples](#examples)
  - [Other Widget(s) You May Find Useful:](#other-widgets-you-may-find-useful)

<!-- ## Demo
[🔗 Animation Demo](https://fml.dev/#/assets/templates/examples/animation-example1.xml) -->

## Usage
For starting and controlling the animation, see [ANIMATE](./Animate). SCALE will scale a widget and its children up (positive) or down (negative) in relation to its original size and animate the transition.

#### Ideals:
- To animate scale of widgets, such as magnifying an object, or making a button appear to 'pulse'.

#### Restrictions:
- SCALE will scale the widget and its children as one unit, equally in the x and y directions.
- If multiple animations are desired to happen in sync or from the same animate() call, use [ANIMATE](./Animate) to chain multiple Animation children together.

## Attributes :: [BaseWidget](./BaseWidget) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| align | string | 'center' | The origin of where the scale takes place.| |
| from | double | 0 | The starting value of the animation.| |
| to | double   | 1 | The end value of the animation. 1 is equal to 100% of the widgets original size. Negative will scale the widget down. | |
| begin | double | 0 | The start point between 0 and 1 of the controller ticking. Used to offset the animation from others.| |
| end | double | 1 | The end point between 0 and 1 of the controller ticking. Used to offset the animation from others.| |
| curve | string  | linear  | The curve for the Animation. If a child of ANIMATE, the curve will be compounded.| |
| duration | int(ms)  | 1000  | The duration an animation has to complete in milliseconds. Overridden by ANIMATE. | |
| autoplay | bool  | false  | Start animation upon building the widget. Overridden by ANIMATE. | |
| runonce | bool | false | If the animation should only run a single time when animate() is called or autoplay is triggered. Subsequent animate() calls will not run once this has triggered. Overridden by ANIMATE.| |
| onstart | event | | The event string that triggers when the animation is called to play in either direction. | |
| oncomplete | event | | The event string that triggers when the animation completes in the forward direction. | |
| ondismiss | event | | The event string that triggers when the animation completes in the reverse direction. | |

## Methods
| Name            | Type   | Description |
|-----------------|--------|-------------|
| animate()         |        | Plays the animation in its current direction, at its current position. If it has completed, animate() will reverse the animation direction.  | |
| start()         |        | Alternate call of animate(). | |
| stop()         |        | Stops the animation at its current position. | |
| reset()         |        | Resets the animation to 0. | |

### Transition Curves
`linear`
`lineartoeaseout`
`fastlineartosloweasein`
`fastoutslowin`
`decelerate`
`ease`
`easein`
`easeintolinear`
`easeinsine`
`easeinquad`
`easeincubic`
`easeinquart`
`easeinquint`
`easeinexpo`
`easeincirc`
`easeinback`
`easeout`
`easeoutsine`
`easeoutquad`
`easeoutcubic`
`easeoutquart`
`easeoutquint`
`easeoutexpo`
`easeoutcirc`
`easeoutback`
`easeinout`
`easeinoutsine`
`easeinoutquad`
`easeinoutcubic`
`easeinoutquart`
`easeinoutquint`
`easeinoutexpo`
`easeinoutcirc`
`easeinoutback`
`slowmiddle`
`bouncein`
`bounceout`
`bounceinout`
`elasticin`
`elasticout`
`elasticinout`

## Examples

```xml
<!--We can call the ID of the widget.animate() to animate the first animation-->
<BUTTON id="scalebtn" enabled="{toggleenabled}" onclick="scalebtn.animate();" type="outlined" radius="72" color="purple">
    <!--Single or multiple animations can be given as children to viewable widgets-->
    <SCALE from="1" to="0.85" curve="elasticInOut" oncomplete="this.animate()"/>
    <BOX height="72" width="42" center="true">
        <ICON icon="animation" color="purple" size="36"/>
    </BOX>
</BUTTON>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/animation-example1.xml)

![Animation](https://fml.dev/images/docs/animation.gif)

### Other Widget(s) You May Find Useful:
- [Events](./Event)

