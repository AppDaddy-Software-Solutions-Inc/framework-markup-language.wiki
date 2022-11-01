## Overview

The [`IFRAME`](./Iframe) widget renders an inline frame within the widget across all devices.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Busy Attributes](#center-attributes)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
        - [(*fig. b*)](#fig-b)
        - [(*img. b*)](#img-b)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
[`IFRAME`](./Iframe) allows for rendering of an inline frame within an application from a specified source.

#### Ideals:
- [`IFRAME`](./Iframe) is used to display inline frames that are needed to be brought within an FML application and bind to its data.

#### Restrictions:
- [`IFRAME`](./Iframe) should ensure that a connection can be established to the url provided, ideally the file will be located within the application.
- The iFrame source should follow all [`guidelines`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe) regarding iFrames.



## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | string | null   | The id of the container used for databinding. It is inherited from the base ['WIDGET']|
| visible         | bool   | true   | The visibility of the widget.|
| url | url | '' | The source of the iFrame.|

## Examples

An XML example of a [`IFRAME`](./Iframe) displaying a banking portal within the application and returning data.
 
###### (*fig. a*)
```xml
<FML>
     <TEXT value="requestid {frame1.requestid}" />
     <TEXT value="institution {frame1.institution}" />
     <TEXT value="step {frame1.step}" />       
     <BOX id="frame1container" width="90%" height="85%" visible="true" color="#f5f7fc">
            <IFRAME id="frame1" url="flinks.html" width="100%" height="100%"/>					
     </BOX>
</FML>
```
###### (*img. a*)
![HTML Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/HTML-figa.png)


## Other Widgets You May Find Useful:
- [HTML](./HTML)
- [Datasources](./Datasources)

