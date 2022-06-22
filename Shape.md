# Template  <!-- omit in toc -->

## Overview
The `SHAPE` widget draws a shape with style options to colour or outline the shape.
<br/> 
<br/>

#### Table Of Contents
- [Overview](#overview)
    - [Table Of Contents](#table-of-contents)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
      - [Children:](#children)
- [Widget Attributes](#widget-attributes)
- [Examples](#examples)
        - [(*img. a*)](#img-a)
        - [(*fig. a*)](#fig-a)
  - [Other Links You May Find Useful:](#other-links-you-may-find-useful)


<br/> 


## Usage
`SHAPE` is a great way to add a stylized constrained background.
<br/>



#### Ideals:
- Short and concise covering basics
- Recommendations considering real use-cases
- Consistent layout applicable to all widgets
<br/>
#### Restrictions: 
##### Children:
Any but will require a self-constrained layout
<br/>
<br/> 
## Widget Attributes

| Name        | Type    | Req | Default     | Description                                                      |
|-------------|---------|:---:|-------------|------------------------------------------------------------------|
| type        | String  |     | 'box'       | box / circle / elipse / rectangle / square                       |
| width       | double  | ✔   | (radius)    |                                                                  |
| height      | double  | ✔   | (radius)    |                                                                  |
| radius      | double  | ✔   |             | If you don't specify a width or height you must specify a radius |
| color       | Color   |     | transparent |                                                                  |
| border      | Boolean |     | false       | Allows a stroke around the border of the shape                   |
| bordercolor | Color   |     | black       |                                                                  |
| borderwidth | Double  |     | 1.0         |                                                                  |
<br/>
<br/> 

## Examples
<br/> 


![Shapes on a Canvas forming a joystick](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/SHAPE.png)
###### (*img. a*)


```xml
<POSITIONED vcenter="0.0" hcenter="0.0">
    <SHAPE type="circle" width="20.0" height="50.0" color="purple" />
</POSITIONED>
<POSITIONED vcenter="-80.0" hcenter="0.0">
    <SHAPE type="circle" width="35.0" height="35.0" color="pink" />
</POSITIONED>
<POSITIONED vcenter="80.0" hcenter="0.0">
    <SHAPE type="square" width="64.0" height="64.0" color="orange" border="true" borderwidth="3.0" bordercolor="blue"/>
</POSITIONED>
	
```
###### (*fig. a*)

<br/> 
<br/> 
<br/>

### Other Links You May Find Useful:
- [POSITIONED](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Positioned-XML-Element-Wrapper)
- [CANVAS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Canvas-Layout-Widget)
<br/>
<br/>
<br/>