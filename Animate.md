## Overview

The [`ANIMATE`](./Animate) widget allows a user to add multiple Animations to a that are synced to the same controller and animate() event call. When using individual animations such as SLIDE as direct children of widgets, they will each act as their own separate animation. When ANIMATE has children such as SLIDE and FLIP, they are compounded to act synchronously together on the animate() call.

> *Currently FML has transition based animations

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
Animations are triggered by [`Events`](./Event) `<id>.animate('animationid'), <animationid>.animate()` or `autoplay=true`. Animations will tick until stop() is called, or they reach their intended final position. Animations can be called in two ways. Calling id.animate() of the Animations parent will animate the widget's first animation child if an animation ID is not specified such as id.animate('animationid'). If the id is that of the animation, it will have the same effect.

#### Ideals:
- To sync multiple Animations to the same animate() call. Animations when running simultaneously should always be part of an ANIMATE widget to preserve overhead.

#### Restrictions:
- ANIMATE should be used when there are multiple animation or transition children acting in unison on a widget. For example FADE and SIZE.
- ANIMATE, Like TOOLTIP is a child of the widget it affects, and can only take other Animations as it's children.
- ANIMATE always ticks between 0 and 1, assigning values and offsets to its children can influence when each child begins and ends, and their max or min start and end values. 
- ANIMATE will do nothing if not given children.
- Animations should never be given to a widget if not used.
- If only single transition effects are desired per animate() call, use them directly instead of ANIMATE.

## Attributes :: [BaseWidget](./BaseWidget) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| curve | string  | linear  | The animation curve for all of the children.| |
| duration | int(ms)  | 1000  | The duration an animation has to complete in milliseconds | |
| autoplay | bool  | false  | Start animation upon building the widget. | |
| runonce | bool | false | If the animation should only run a single time when animate() is called or autoplay is triggered. Subsequent animate() calls will not run once this has triggered. | |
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
    <BOX width="100" height="100" halign="end" radius="10" color="#F5F5F7">
        <BOX height="50" width="50" layout="stack" center="true">
                <ICON icon="keyboard_arrow_right" size="36" color="black" />
                <BUTTON onclick="i1.animate();">
                    <ICON id="i1" icon="keyboard_arrow_left" size="36" color="black">
                        <!--Using from and to attributes, we can control the values of individual animations-->
                        <ANIMATE id="a1" curve="linear" duration="500">
                            <!--SLIDE uses an x,y offset for from and to-->
                            <!--SLIDE and ROTATE will  happen in unison-->
                            <SLIDE to="0.2,0" from="0,0"/>
                            <ROTATE from="0.5" to="0"/>
                        </ANIMATE>
                    </ICON>
                </BUTTON>
        </BOX>
    </BOX>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/animation-example1.xml)

![Animation](https://fml.dev/images/docs/animation.gif)

### Other Widget(s) You May Find Useful:
- [Events](./Event)

