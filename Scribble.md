## Overview

The [`SCRIBBLE`](./Scribble) widget allows a user to draw within the widget and is a form field. `SCRIBBLE` drawings can be uploaded as UTF8 encoded PNG images.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
  - [Scribble with a `POST`](#scribble-with-a-post)
  - [Scribble Signature](#scribble-signature)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
The `SCRIBBLE` widget is used to provide a drawing canvas for items such as signatures on mobile. It is also a form field so when utilized within a [`FORM`](./Form) it will automatically be put in the posting body or it can be manually passed like in the [example](#examples) below.
#### Ideals:
- To provide a drawable area for users.
- To allow user signatures.

#### Restrictions:
- `SCRIBBLE` only produces as a UTF8 Base64 string value.

## Attributes :: [VisibleWidget](./VisibleWidget) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id              | string   | null   | The id of the widget used for databinding. | ✔ |
| width      | int  | 300 | The width of the scribble, **must** be set to an int to output a constant image size. | ✔ |
| height       |  int | 200 |  The height of the scribble, **must** be set to an int to output a constant image size. | ✔ |
| visible         | bool | true | If the widget is visible. |  |
| enabled         | bool | true | If the widget is interactable. |  |
| editable        | bool | true | If the widget is editable. |
| value           | utf8  | null | UTF8 Base64 encoded string of the image |
| mandatory       | bool   | false |   If the widget will allow the form to post if the value is null.  |
| post            | bool | null | If the widget will post when visible="false", visible="true" or at all. |

## Examples

### Scribble with a [`POST`](./Datasources#post)
```xml
<FML>
    <POST id="upload" url="https://a.website/api/agreement/signature" onsuccess="" onfail="toast('{upload.statuscode} error from API')">
        <BODY>
            <agreement>
                <signature><![CDATA[data:image/png;base64,{signature}]]></signature>
            </agreement>
        </BODY>
    </POST>
    <BOX width="500" height="500" center="true">
        <SCRIBBLE id="signature" visible="true" enabled="true" />
        <BUTTON type="elevated" label="Agree" enabled="=!noe({signature})" onclick="upload.fire()" />
    </BOX>
</FML>
```
### Scribble Signature
![Scribble Signature](https://fml.dev/assets/images/docs/scribble.png)

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/scribble-example1.xml&amp;title=Scribble&nbsp;Example1)

## Other Widgets You May Find Useful:
- [Datasources](./Datasources)
- [`FORM`](./Form)

