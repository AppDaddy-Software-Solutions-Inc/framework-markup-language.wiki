## Overview

The [`ANIMATE`](./Animate) widget allows a user to add multiple Animations together, syncing with an `animate()` event call. When using individual animations such as [`SLIDE`](./Slide) as direct children of a viewable widget, they will each act as their own separate animation and require separate calls. When [`ANIMATE`](./Animate) is used, when supplied children such as [SLIDE](./Slide) and [`FLIP`](./Flip), they are compounded to act synchronously together on the animate() call.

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
Animations are triggered by [`Events`](./Event) `<id>.animate('animationid'), <animationid>.animate()` or `autoplay=true`. Animations will tick until `stop()` is called, or they reach their intended final position. Animations can be called in three ways. Calling `id.animate()`, with the id being the Animations parent, will animate the widget's first animation child if an ID of an animation is not specified such as `id.animate('animationid')`. If the prefix id is that of the animation, such as `animationid.animate()` it will call that animation directly and animate the parent.

## Children
Animation children such as [`FADE`](./Fade), [`SLIDE`](./Slide) and [`TWEEN`](./Tween) can be supplied as the individual animation, or given as children to the [`ANIMATE`](./Animate) widget to sync them together.

```xml
<BUTTON id="scalebtn" enabled="{toggleenabled}" onclick="scalebtn.animate();" type="outlined" radius="72" color="purple">
     <!--Animations are given in order, SCALE will happen when no animationid is supplied-->
     <!--Single animations can be given as children to viewable widgets and will act individually-->
     <SCALE from="1" to="0.85" curve="elasticInOut" oncomplete="a2.animate()" ondismiss="a2.animate()"/>

     <!--Multiple animations can be given as children to ANIMATE and will act in unison-->
     <ANIMATE id="a2" curve="linear" duration="500" oncomplete="this.animate()">
          <!--SLIDE and ROTATE will happen together with the call of a2-->
          <SLIDE to="0.2,0" from="0,0"/>
          <ROTATE from="0.5" to="0"/>
     </ANIMATE>
     <BOX height="72" width="42" center="true">
          <ICON icon="animation" color="purple" size="36"/>
     </BOX>
</BUTTON>
```

#### Ideals:
- To sync multiple Animations to the same `animate()` call. Animations when running simultaneously should always be part of an `ANIMATE` widget to preserve overhead, rather than using events and timers to trigger them in order.

#### Restrictions:
- [`ANIMATE`](./Animate) should be used when there are multiple animation or transition children acting in unison on a widget. For example [`FADE`](./Fade) and [`SIZE`](./Size).
- [`ANIMATE`](./Animate), Like [`TOOLTIP`](./Tooltip) is a child of the widget it affects, and can only take other Animations as it's children.
- [`ANIMATE`](./animate) always ticks between 0 and 1, assigning values and offsets to its children can influence when each child begins and ends, and their max or min start and end values. 
- [`ANIMATE`](./Animate) will do nothing if not given children.
- Animations should never be given to a widget if not used.
- If only single transition effects are desired per `animate()` call, use them directly instead of [`ANIMATE`].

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

