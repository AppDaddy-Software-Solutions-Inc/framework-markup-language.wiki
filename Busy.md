## Overview

The [`BUSY`](./Busy) widget expands to fill an area with a semi transparent box and a loading spinner. [`BUSY`](./Busy) is a purely a visual widget designed to prevent a user from interacting with the underlying page and/or notify a user that an action is in progress.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Center Attributes](#center-attributes)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
[`BUSY`](./Busy) is best used to notify a user that an action is happening.

#### Ideals:
- Setting the `visible` attribute tied to an event attribute such as `onclick`, `onstart`, `onsuccess` or `onfail`.
- Using busy as the topmost element of a [`STACK`](./Stack) to block a user from inputting more events until the process is complete.

#### Restrictions:
- [`BUSY`](./Busy) will block interaction with its underlying siblings if in a stack, and therefore must always be set correctly.
- [`BUSY`](./Busy) will expand to fill its parent.

## Center Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | string | null   | The id of the container used for databinding. It is inherited from the base ['WIDGET']|
| visible         | bool   | true   | The visibility of the widget.|
| size | int | 20 | The size of the busy spinner.|

## Examples

An XML example of a [`BUSY`](./Busy) being set by requesting data from a [`GET`](./Post) datasource. It is important we remember to handle removal of busy with all possible occurrences for a widget.
 
```xml
<FML>
    <GET id="get1" autoexecute="false" url="testurl.com" onsuccess="b1.set(false, visible);" onfail="b1.set(false, visible);toast('Data Failed');"/>

    

        <STACK center="true">
			<BUTTON label="load data" onclick="b1.set(true, visible);get1.start();"/>

			<BUSY id="b1" visible="false"/>
	</STACK>
    
</FML>
```
###### (*fig. a*)

![Busy Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/BUSY-figa.png)

###### (*img. a*)

## Other Widgets You May Find Useful:
- [Button](./Button)
- [Datasources](./Datasources)

