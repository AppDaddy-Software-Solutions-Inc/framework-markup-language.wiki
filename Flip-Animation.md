## Overview

The [`FLIP`](./Flip-Animation) widget allows a user to animate a widget flipping such as a box, card, icon, and more. The FLIP Animation will set its parents first child and second child as each face of the animation. Visibility can be toggled using the flip widgets side="" attribute if the face or parent widget has transparency.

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
For starting and controlling the animation, see [ANIMATE](./Animate). Fade ticks between the `start` and `end` attributes. The range for opacity is from 0-1, 1 being fully opaque 0 being fully invisible. If 

#### Ideals:
- To flip a decorated widget and create two faces such as a box. 

#### Restrictions:
-If multiple animations are desired to happen in sync or from the same animate() call, use [ANIMATE](./Animate) to chain multiple children together.

## Attributes :: [BaseWidget](./BaseWidget) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| direction | string | 'horizontal' | The direction of the flip: 'horizontal' or 'vertical'| |
| side | string | 'front' | The face that is showing currently: 'front' or 'back'| |
| from | double | 0 | The starting value of the animation.| |
| to | double   | 1 | The end value of the animation. 1 is equal to 180 degrees of rotation.| |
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
<LINK onclick="p1.set({data.url})">
    <BOX center="true" color="=endswith({dbExample.url},{data.url}) ? {THEME.inverseprimary} : {THEME.oninversesurface}" elevation="0.1" id="flipcard"
        layout="stack"
        opacity="0.8" pad="10" radius="3">
        <FLIP duration="600" id="cardflip" />
        <CENTER>
            <SCROLLER>
                <TEXT size="12" value="{data.description}" />
            </SCROLLER>
        </CENTER>
        <CENTER>
            <COL expand="false" halign="center">
                <ICON color="{data.color}" icon="{data.icon}" />
                <TEXT size="12" value="{data.title}" />
            </COL>
        </CENTER>

    </BOX>
</LINK>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/animation-example1.xml)

![Animation](https://fml.dev/images/docs/animation.gif)

### Other Widget(s) You May Find Useful:
- [Events](./Event)

