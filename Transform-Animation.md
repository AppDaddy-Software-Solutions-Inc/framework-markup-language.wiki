## Overview

The [`TRANSFORM`](./Transform-Animation) widget allows a user to animate a pseudo-3d transformation of a widget and its children, including skewing, xy axis rotation, and xyz translation effects.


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
For skewing and animating 3d transformations of a widget and its children. If no skew or xy axis rotation is desired (no '3d' effects), use the [ROTATE](./Rotate-Animation) animation. If a simple flip effect is desired, try the [FLIP](./Flip-Animation) animation.

#### Ideals:
- To create more complex 3d animations such as a rotating cube.

#### Restrictions:
- TRANSFORM requires more granular settings than a simple ROTATE. If 3 dimensions are not required.
- If z axis rotation is needed, combine with ROTATE using ANIMATE.
- If multiple animations are desired to happen in sync or from the same animate() call, use [ANIMATE](./Animate) to chain multiple Animation children together.

## Attributes :: [BaseWidget](./BaseWidget) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| align | string | 'center' | The position alignment of the origin relative to the size of the widget.| |
| rotatefrom | 0,0 |  | The starting value of the rotation effect.| |
| rotateto | 0,0 |  | The end value of the rotation effect. | |
| translatefrom | 0,0,0 |  | The starting values of the translation effect.| |
| translateto | 0,0,0 |  | The end values of the the translation effect. | |
| warp | double | 15 | The amount of perspective skew when rotating along the x and y axis. | |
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

<FML>
     <STACK center="true">

          <BOX id="b2" width="80" height="80" color="green" center="true">
               <ANIMATE oncomplete="button1.enabled.set(true)">
                    <TRANSFORM rotateto="-0.5,0" rotatefrom="0,0" translateto="100,100,-80" translatefrom="0,0,0" />
                    <TWEEN id="t2" />
               </ANIMATE>
               <IMAGE url="assets://images/fml-logo.png" icon="save" visible="={t2} &gt;  0.5">
                    <TRANSFORM rotatefrom="-0.5" />
               </IMAGE>
               <BUTTON label="CLICK ME" onclick="b2.animate();" visible="={t2} &lt;  0.5" />
          </BOX>

          <BOX id="b3" width="80" height="80" color="yellow" center="true">
               <ANIMATE oncomplete="button1.enabled.set(true)">
                    <TRANSFORM rotateto="-0.5,0" rotatefrom="0,0" translateto="0,100, -80" translatefrom="0,0,0" />
                    <TWEEN id="t3" />
               </ANIMATE>
               <IMAGE url="assets://images/fml-logo.png" icon="save" visible="={t3} &gt;  0.5">
                    <TRANSFORM rotatefrom="-0.5" />
               </IMAGE>
               <BUTTON label="CLICK ME" onclick="b3.animate();" visible="={t3} &lt; 0.5" />
          </BOX>

          <BOX id="b4" width="80" height="80" color="blue" center="true">
               <ANIMATE oncomplete="button1.enabled.set(true)">
                    <TRANSFORM rotateto="-0.5,0" rotatefrom="0,0" translateto="-100, 100 , -80" />
                    <TWEEN id="t4" />
               </ANIMATE>
               <IMAGE url="assets://images/fml-logo.png" icon="save" visible="={t4} &gt; 0.5">
                    <TRANSFORM rotatefrom="-0.5" />
               </IMAGE>
               <BUTTON label="CLICK ME" onclick="b4.animate();" visible="={t4} &lt;  0.5" />
          </BOX>

     </STACK>

     <BUTTON id="button1" enabled="false" label="Reset" onclick="b2.animate();b3.animate();b4.animate();this.enabled.set('false')" />

</FML>

```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/animation-example1.xml)

![Animation](https://fml.dev/images/docs/animation.gif)

### Other Widget(s) You May Find Useful:
- [Events](./Event)

