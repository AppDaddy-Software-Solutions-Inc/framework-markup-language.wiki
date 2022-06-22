

### Overview
The `MENU` widget is a [`Framework Widget`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Framework-Widgets) that displays a full screen tiled menu. 

##### Table Of Contents
- [Overview](#overview)
    - [Table Of Contents](#table-of-contents)
- [Attributes](#attributes)
- [Examples](#examples)
      - [View](#view)
      - [Model](#model)
- [Restrictions and Caveats](#restrictions-and-caveats)
    - [Children:](#children)
    - [Ideals:](#ideals)
- [Use Case](#use-case)

### Attributes

| Name            | Type   | Req |
|-----------------|--------|:---:|
| title           | String |     |
| databroker      | String |     |
| color           | Color  |     |
| backgroundcolor | Color  |     |
| backgroundimage | URL    |     |

### Examples
###### View
![Menu w/ Items](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/Menu.jpg)

###### Model
```xml
    <MENU>
		<INCLUDE url="TEST-HEADER" />
		<INCLUDE url="TEST-FOOTER"/>
        <ITEM title="Form Test"         subtitle="Braydens Test" 		    icon="build" 		url="FORM?template=FORM-1"/>
        <ITEM title="Form Test"         subtitle="Jeff's Test" 	         	icon="build" 		url="FORM?template=FORM-TEST1"/>
    </MENU> 
```

### Restrictions and Caveats 

> `MENU` restricts its navigation tiles to the [`ITEM`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Menu-Item-Widget) widget for responsive display.

##### Children:
- [`HEADER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/HEADER-&-FOOTER-XML-Template-(inc.-Breadcrumb-&-Toolbar))
- [`FOOTER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/HEADER-&-FOOTER-XML-Template-(inc.-Breadcrumb-&-Toolbar))
- [`ITEM`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Menu-Item-Widget)

##### Ideals:
* Best used when navigating between large sections/categories would be convoluted without a dedicated display menu

### Use Case
* Use a `MENU` when you want the user to know all the choices they have for navigating

