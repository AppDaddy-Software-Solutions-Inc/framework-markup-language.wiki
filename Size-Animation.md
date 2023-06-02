## Overview

The [`SIZE`](./Size-Animation) widget allows a user to animate between sizes of a widget in the x or y directions while leaving the children to determine their own size. To animate the scale of a widget and its children at once, see [SCALE](./Scale-Animation). 

It is important that the widget SIZE is applied to does not have a given fixed constraint (such as width or height) in the dimension you are trying to alter. 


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
For starting and controlling the animation, see [ANIMATE](./Animate). SIZE will attempt to contstrain the width or height of a widget, while allow the children to determine their own size and layout based on the animated widgets current constraints during the animation.

#### Ideals:
- To animate size of widgets, such as growing a BOX to display more content.

#### Restrictions:
- SIZE will alter the constraints imposed on the children if no hard constraints are present.
- SIZE cannot grow a widget over its given hard constraint. Setting the from or to > 1 will not alter the size of the widget.
- To alter a given width or height, try binding to a tween.
- If multiple animations are desired to happen in sync or from the same animate() call, use [ANIMATE](./Animate) to chain multiple Animation children together.

## Attributes :: [BaseWidget](./BaseWidget) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| align | string | 'center' | The origin of where the sizing is aligned: 'start', 'end' or 'center'.| |
| size | string | 'width' | The sizing to take affect: 'height' or 'width'| |
| from | double <= 1 | 0 | The starting value of the animation as a factor of the original widgets size.| |
| to | double <= 1 | 1 | The end value of the animation as a factor of the original widgets size. 1 is equal to the widgets original size during layout, or 100%. A widget cannot be sized to larger that 100% of its layout dimension using SIZE.| |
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
<BOX width="200" height="200">
     <LINK enabled="{toggleenabled}" onclick="sizebtn.animate();" type="outlined" >
          <BOX  id="sizebtn"  color="purple" center="true">
               <SIZE from="1" to="0.5" curve="elasticInOut" oncomplete="this.animate()"/> 
               <ICON icon="animation" color="red" size="36"/>
          </BOX>
     </LINK>
</BOX>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/animation-example1.xml)

![Animation](https://fml.dev/images/docs/animation.gif)

### Other Widget(s) You May Find Useful:
- [Events](./Event)

