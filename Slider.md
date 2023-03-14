## Overview

The [`SLIDER`](./Slider) creates a user interactable sliding interface for quickly indicating numeric value(s).

#### Table of Contents

- [Overview](#overview)
    - [Table of Contents](#table-of-contents)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
- Use the slider in cases where a user needs to select a numeric amount but a dropdown [`SELECT`](./Select) containing all relevant values would be long/unnecessary. On the other hand if there are too many values within a Slider consider a value [`INPUT`](./Input) instead.  

#### Ideals:
- Slider is great for smaller ranges and quick adjustments
- Each value/division between the minimum and maximum should be an acceptable output
- Sliders should not have a large range without divisions as it will be hard for the user to select the correct value

#### Restrictions:
- The minimum must be less than the maximum 
- Sliders can only have even divisions of the full range of values
- Sliders always have an initial value, ensure that where employing Slider you expect and account for that
- Slider divisions should always divide to a whole number given the range, see [fig.a](#fig-a)

## Attributes :: [FormField](./FormField) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id        | string    | null  | The id of the widget for binding | |
| value     | num       | n/a   | The initial and current value |✔️|
| minimum   | num       | n/a   | The minimum value the slider goes down to |✔️|
| maximum   | num       | n/a   | The maximum value the slider goes up to |✔️|
| divisions | num       | null  | How many divisions within the min-max range there should be |
| range     | bool      | false | Should the slider allow for a ranged value |

## Examples

###### (*fig. a*)   
```xml
<FML>
    <CENTER>
        <SLIDER id="s1" color="blue" minimum="1" maximum="4" value="2" width="300" divisions="3"/>
        <SLIDER id="s2" color="cyan" minimum="0" maximum="100" value="100" width="300"/>
        <SLIDER id="s3" color="teal" minimum="0" maximum="100" value="20,60" width="300" range="true"/>
    </CENTER>
</FML>

```

###### (*img. a*)
![Slider Example](https://fml.dev/assets/images/docs/slider.png)

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/slider-example1.xml&amp;title=Slider&nbsp;Example1)

## Other Widgets You May Find Useful:
- [`SELECT`](./Select)
- [`INPUT`](./Input)
- [`VAR`](./Variable)

