## Overview

The [`ANIMATION`](./Animation) widget adds animations/transitions to children.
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
Animations are triggered by [`Events`](./Event) (`animate(animationname, enabled?);`) or `autoplay=true`, they can improve the user experience and enhance the design.

#### Ideals:
- Animate widgets when they need to change and it would be abrupt to the user if it happened without a transition

#### Restrictions:
- Avoid animating widgets for the sake of animating, animating an interaction that is unimportant can draw the user from the main focus of the application

## Attributes :: [BaseWidget](./BaseWidget) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| visible | bool  | true  | Whether or not you can click the link. | |
| type | string  | null  | The animation/transition type | ✔️ |
| repeat | int  | 1 | How many times to loop the animation | |
| reverse | bool  | false  | Play animation in reverse when repeating | |
| from | double  | 0  | Start value, min 0, max 1| |
| to | double  | 1  | End value, max 1 min 0 | |
| transition | string  | linear  | The animation transition curve | |
| duration | int(ms)  | 1000  | The duration an animation has to complete in milliseconds | |
| autoplay | bool  | false  | Start animation on page load | |
| axis     | string (horizontal, vertical)  | horizontal  | for `flip` animations, the axis to flip | |
| anchor   | string(topLeft, centerLeft, bottomLeft, topCenter, center, bottomCenter, topRight, centerRight, bottomRight) | center | for `flip` animations, the anchor point of the flip | |

## Methods
| Name            | Type   | Description |
|-----------------|--------|-------------|
| start()         |        | Starts the an animation. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.start() | |
| stop()          |        | Stops the an animation. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.stop() | |

### Transition Types
`rotate`
`fade`
`flip`
`scale`
`slide`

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
    <VAR id="flashing" value="false" />
    <VAR id="isclosed" value="false" />

    <SCROLLER>
        <BOX height="100" width="300" center="true">
            <ANIMATION id="scaleanim" type="scale" repeat="2" reverse="true" from="1" to="0.85" transition="elasticInOut" duration="100">	
                <BUTTON enabled="{toggleenabled}" onclick="animate('scaleanim', true);animate('slidebounceanim', true);animate('slideeaseanim', true);animate('fadeanim', !{flashing});flashing.set(!{flashing});animate('slideanim', true);animate('rotateanim', true);wait('{rotateanim.duration}ms');isclosed.set(!{isclosed});" type="outlined" radius="72" color="purple">
                    <BOX height="72" width="42" center="true">
                        <ICON icon="animation" color="purple" size="36"/>
                    </BOX>
                </BUTTON>
            </ANIMATION>
        </BOX>
        <BOX height="50" width="300" center="true" radius="20">
            <LINK onclick="animate('slidebounceanim', true);">
                <BOX height="20" width="280" color="#EEEEEE">
                    <ANIMATION id="slidebounceanim" type="slide" repeat="2" reverse="true" from="0" to="1" transition="bounceOut" x="13" y="0" duration="1000">	<!-- x: (280 - 20) / 20 = 13 -->
                        <BOX height="20" width="20" color="blue" radius="20" />
                    </ANIMATION>
                </BOX>
            </LINK> 
        </BOX>
        <BOX height="50" width="300" center="true" radius="20">
            <LINK onclick="animate('slideeaseanim', true);">
                <BOX height="20" width="280" color="#EEEEEE">
                    <ANIMATION id="slideeaseanim" type="slide" repeat="2" reverse="true" from="1" to="0" transition="easeInOut" x="13" y="0" duration="1000"> <!-- x: (280 - 20) / 20 = 13 -->
                        <BOX height="20" width="20" color="blueaccent" radius="20" />
                    </ANIMATION>
                </BOX>
            </LINK>
        </BOX>

        <ROW>
            <PADDING all="20">
                <BOX width="100" height="100" center="true" radius="100" color="#F7F6F5" layout="stack">
                    <ANIMATION id="fadeanim" type="fade" repeat="0" reverse="true" from="1.0" to="0" duration="1000">
                        <BOX width="64" height="64" color="blur" center="true">
                            <ICON icon="star" color="amber" size="64" />
                        </BOX>
                    </ANIMATION>
                    <LINK onclick="animate('fadeanim', !{flashing});flashing.set(!{flashing});">
                        <ICON icon="star" color="orange" size="48" />
                    </LINK>
                </BOX>
            </PADDING>

            <PADDING all="20">
                <BOX width="100" height="100" halign="end" radius="10" color="#F5F5F7">
                    <BOX height="50" width="50"  layout="stack">
                        <CENTER>
                            <ICON icon="keyboard_arrow_right" size="36" color="black" />
                        </CENTER>
                        <CENTER>
                            <ANIMATION id="slideanim" type="slide" repeat="1"  from="={isclosed} == true ? 0 : 0.15" to="={isclosed} == true ? 0.15 : 0" transition="linear" duration="500">
                                <ANIMATION id="rotateanim" type="rotate" repeat="1" from="={isclosed} == true ? 0.5 : 0" to="={isclosed} == true ? 0 : 0.5" transition="linear" duration="500">	
                                    <LINK onclick="animate('slideanim', true);animate('rotateanim', true);wait('{rotateanim.duration}ms');isclosed.set(!{isclosed});"><ICON icon="keyboard_arrow_left" size="36" color="black" /></LINK> <!-- x: (280 - 20) / 20 = 13 -->
                                </ANIMATION>
                            </ANIMATION>
                        </CENTER>
                    </BOX>
                </BOX>
            </PADDING>
        </ROW>
    </SCROLLER>
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/animation-example1.xml)

![Animation](https://fml.dev/images/docs/animation.gif)

### Other Widget(s) You May Find Useful:
- [Events](./Event)

