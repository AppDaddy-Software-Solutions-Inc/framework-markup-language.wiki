## Overview

The [`FILE`](./File) widget is a `datasource` that opens the native filepicker allowing the user to store a single or multiple files. When a file is chosen, [`FILE`](./File) encodes the file in base 64 and stores the data within itself.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Examples](#examples)
        - [(*fig. a*)](#fig-a)
        - [(*img. a*)](#img-a)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
Anywhere the user needs to choose a file.

#### Ideals:
- For selecting and including files that can be any format, including images.

#### Restrictions:
- You should never use an `evaluation` or `event` the `value` of [`FILE`](./File) as it is not performant to parse an entire base64 string.
- In order to include the file in a FORM, a hidden [`INPUT`](./Input) bound to the [`FILE`](./File) value should be used.

##Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id          | string     | null   | The id of the widget used for databinding. |
| visible   | bool     | true   | Setting the widgets visibility. |
| mandatory      | bool     | false   | Alerts a user when trying to submit a form without checking the widget. |
| editable       |  Bool | true   |  Sets whether or not the user can check the box. |
| enabled       | bool  | true   | Greys out the widget, as well as setting editable to false|
| data        | string   | null   | The Datasource id tied to the widgets data-bindings. See [Datasources](./Datasources). |
| value        | string   | null   | The initial value that the widget will mark as selected, can be a list seperated by commas. |
| post       | bool   | null   | Allows the field to be posted when visibility on the widget or its parent is false. If it is false it will never post the value. If left as null, it will post if visible. |
| minimum       | int   | null   | The minimum amount of files the [`FILEPICKER`] will accept. |
| maximum      | int   | null   | The maximum amount of files the [`FILEPICKER`] will accept. |
| isempty | bool | true | Returns true if the list is empty. | |
| allow | bool | true | Returns true if the list is empty. | |
| onstart | bool | true | Returns true if the list is empty. | |
   

## Data Bindables
| Name            | Type   | Description |
|-----------------|--------|-------------|
| file || The base64 string representing the file. | |
| name || The name of the image file specified by the device. | |
| type || The mimeType of the file. | |
| size || The size of the file. | |
| extension || The extension type of the file. | |



## Events
| Name            | Type   | Description |
|-----------------|--------|-------------|
| start() || Starts the camera. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.start() | |
| stop() || Stops the camera. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.stop() | |
| clear() || Clears the cameras image data. Invoked in any [`EVENT`](./EVENT) string using &lt;id>.clear() | |

## Examples

```xml

```

An example of [`FILEPICKER`](./Filepicker) tied to a postbroker.
###### (*fig. a*)

![Filepicker Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/FILE-figa.png)
###### (*img. a*)

## Other Widgets You May Find Useful:
- [Datasources](./Datasources)

