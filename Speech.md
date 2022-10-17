# Positioned Widget Wrapper  <!-- omit in toc -->

### Overview
The `SPEECH` widget inputs from the microphone and determines speech into text.

##### Table of Contents <!-- omit in toc -->
- [Overview](#overview)
    - [Table Of Contents](#table-of-contents)
- [Attributes](#attributes)
- [Examples](#examples)
      - [View](#view)
      - [Model](#model)
  - [Usage](#usage)
- [Restrictions and Caveats](#restrictions-and-caveats)
    - [Children:](#children)
    - [Ideals:](#ideals)
- [Use Case](#use-case)

### Attributes

| Name   | Type    | Req |
|--------|---------|:---:|
| id     | Int     |  ✔  |
| ~~output~~ | Boolean |     |
| value  | String  |  ✔  |

### Examples
###### View
STT
![Speech To Text](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/STT.png)

###### Model
```xml
<SPEECH id="speech" output="true" value="" />
```

#### Usage
Bind to the id of a `SPEECH` widget, `id="speech"` and the `value` attribute (`{speech.value}`) to output a string as the user speaks
```xml
<TEXT label="RESULT: {speech.value}" color="black" size="11"/>
```

### Restrictions and Caveats 

> Mobile only

> Requires microphone permissions

> Expensive resource

> Can translate for up to 1 minute

> Speech recognition is difficult, mistakes will occur

##### Children:
**N/a**

##### Ideals:
* Short speech patterns, a sentence or two at most.

### Use Case
* Providing accessibility to an input
* Hands free operation