
## Overview

The [`BROWSER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Browser-Widget) widget (https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Framework-Widgets) displays a [`url`](#url) or a .pdf in a web view window and is always at the top of the stack. The browser sizes itself based on its parent and will try to expand to the screen dimensions if not given constraints. When given constraints it will size its width to fit the constraints and become vertically scrollable while maintaining aspect ratio.
<br/>

#### Table Of Contents

- [Browser Attributes](#browserattributes)
- [Usage](#Usage)
  - [Ideals](#ideals)
  - [Restrictions](#restrictions)
- [Examples](#examples)
  - [img. a](#imga)
  - [fig. a](#figa)



<br/>


## Usage

#### Ideals:
- To display a webpage for viewing. 
- To display a .pdf link to a manual or other resource. 

#### Restrictions:
- Items positioned on top of [`BROWSER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Browser-Widget) will be hidden as this widget is built on top of the stack.
- Users can interact with links within the [`BROWSER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Browser-Widget) page.
- PDF links must contain ".pdf " to be displayed correctly. 

<br/>
<br/>



## Browser Attributes
| Name            | Type   | Default | Description | Req |
|-----------------|--------|---------|-------------|:---:|
| url             | String |   null   | The String of a URL or .pdf URL to be displayed.            |  ✔  |  
<br/> 
<br/>

## Examples
<br/>

An XML example showing a [`BROWSER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Browser-Widget) widget's default behavior.


```xml
<?xml version="1.0" encoding="utf-8"?>
<BROWSER id="BROWSER-1" version="1.00">
	<URL> <![CDATA[YOUR URL HERE]]> </URL>
</BROWSER>
```
###### (*fig. a*)
![Browser Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/BROWSER-figa.png)
###### (*img. a*)

['BROWSER'] with added constraints. 
```xml
<?xml version="1.0" encoding="utf-8"?>
<TEMPLATE id="BROWSER-2" version="1.00">
	<CARD width="500" height="300" color="blue">
	<BROWSER>
		<URL> <![CDATA[https://www.howmanypeopleareinspacerightnow.com/]]> </URL>
	</BROWSER>
	</CARD>
</TEMPLATE>
```
###### (*fig. b*)

![Browser Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/BROWSER-figb.png)
###### (*img. b*)
<br/>
<br/>


### Other Links You May Find Useful:
- [Framework Widget]()
- [Databroker Widget]()
<br/>
<br/>
<br/>
