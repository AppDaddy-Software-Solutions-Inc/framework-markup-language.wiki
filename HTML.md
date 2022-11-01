## Overview

The [`HTML`](./Busy) widget renders HTML5 and CSS as native flutter widgets, as supported by the [`flutter_html`](https://pub.dev/packages/flutter_html) package. It will display on all platforms.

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
[`HTML`](./Busy) is best used to display simple HTML and CSS.

#### Ideals:
- HTML should only be used if using existing html/css is unavoidable as the widget converts HTML into flutter widgets.

#### Restrictions:
- [`HTML`](./Html) is restricted to the styles supported by the [`flutter_html`](https://pub.dev/packages/flutter_html) package.
- [`HTML`](./Html) will expand to fill its parent.
- [`HTML`](./Html)'s value must be within CDATA.

## Busy Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | string | null   | The id of the container used for databinding. It is inherited from the base ['WIDGET']|
| visible         | bool   | true   | The visibility of the widget.|
| size | int | 20 | The size of the busy spinner.|
| expand          | int    | true | If the widget expands to fill its parent, or shrinks to fit its children. |
| width           | int / %    | null   | The width of the widget. |
| height          | int / %    | null   | The height of the widget. |
| maxwidth           | int    | Infinity | The maximum width of the widget. Used when width/height is a % or null.|
| maxheight          | int   |  Infinity | The maximum height of the widget. Used when width/height is a % or null. |
| minwidth           | int    | 0 | The minimum width of the widget. Used when width/height is a % or null. |
| minheight          | int    | 0 | The minimum height of the widget. Used when width/height is a % or null. |

## Examples

An XML example of a [`BUSY`](./Busy) being set by requesting data from a [`GET`](./Post) datasource. It is important we remember to handle removal of busy with all possible occurrences for a widget.
 
###### (*fig. a*)
```xml
<FML>
    <GET id="get1" autoexecute="false" url="testurl.com" onsuccess="b1.set(false, visible);" onfail="b1.set(false, visible);toast('Data Failed');"/>
    <CENTER>
          <BUTTON label="load data" onclick="b1.set(true, visible);wait('2s');get1.start();"/>
    </CENTER>
    <BUSY id="b1" visible="false"/>
</FML>
```
###### (*img. a*)
![Busy Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/BUSY-figa.png)

###### (*fig. b*)
```xml
<FML>
    <BUSY>
        <CENTER>
            <TEXT value="Loading" />
        </CENTER>
    </BUSY>
</FML>
```
###### (*img. b*)
![Busy Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/busy.gif)


## Other Widgets You May Find Useful:
- [Button](./Button)
- [Datasources](./Datasources)

