## Overview

The [`BUSY`](./Busy) widget expands to fill an area with a transparent box and a loading spinner. [`BUSY`](./Busy) is a purely a visual widget designed to prevent a user from interacting with the underlying page and/or notify a user that an action is in progress. [`BUSY`](./Busy) can take children and will put them in a [`STACK`](./Stack)

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes (if part of a parent `FORM`)](#attributes-if-part-of-a-parent-form)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
        - [(*fig. b*)](#fig-b)
        - [(*img. b*)](#img-b)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
[`BUSY`](./Busy) is best used to notify a user that an action is happening.

#### Ideals:
- Setting the `visible` attribute tied to an event attribute such as `onclick`, `onstart`, `onsuccess` or `onfail`.
- Using busy as the topmost element of a [`STACK`](./Stack) to block a user from inputting more events until the process is complete.

#### Restrictions:
- [`BUSY`](./Busy) will block interaction with its underlying siblings if in a stack, and therefore must always be set correctly.
- [`BUSY`](./Busy) will expand to fill its parent.

## Attributes (if part of a parent `FORM`)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| visible | bool | **false** | The visibility of the busy spinner.|
| size | int | 20 | The size of the busy spinner.|
| color | color | THEME.primary | The color of the busy spinner.|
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
    <GET id="get1" autoexecute="false" url="testurl.com" onsuccess="b1.visible.set(false);" onfail="b1.visible.set(false);toast('Data Failed');"/>
    <CENTER>
          <BUTTON label="load data" onclick="b1.visible.set(true);wait('2s');get1.start();"/>
    </CENTER>
    <BUSY id="b1" visible="false"/>
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/busy-example1.xml)

###### (*img. a*)
![Busy Example](https://fml.dev/images/docs/BUSY-figa.png)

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
![Busy Example](https://fml.dev/images/docs/busy.gif)


## Other Widgets You May Find Useful:
- [Button](./Button)
- [Datasources](./Datasources)

