## Overview

The [`BREADCRUMB`](./Breadcrumb) widget returns a clickable navigation breadcrumb trail that sequentially displays the history of pages navigated to. 
#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions:](#restrictions)
- [Breadcrumb Attributes](#breadcrumb-attributes)
- [Examples](#examples)
        - [(*Basic Breadcrumb*)](#basic-breadcrumb)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
Use `BREADCRUMB` to assist in user navigation and navigation stack awareness.

#### Ideals:
- A Direct child of [`HEADER`](./Header) / [`FOOTER`](./Footer) or placed near the top of the page so that it is easy to access for the user.
- Optimized for web/desktop views.
- Use within navigation stacks that don't go very deep but have many options which the user may want to navigate back to specific parts of their stack.
- Use where the navigation history may be relevant to the user.
#### Restrictions:
- Breadcrumb text does not wrap.
- Takes up a lot of horizontal space, consider a [`BUTTON`](./Button)'s `onclick="back()"` event for navigating in vertical layouts.

## Attributes :: [VisibleWidget](./VisibleWidget) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| height          | int    | 25      | The height of the breadcrumb bar |
| color           | string | black   | The Color of the breadcrumb text, takes hex, RGB, and color names. |
| backgroundcolor | string | transparent   | The Color of the breadcrumb bar, takes hex, RGB, and color names. |
| opacity         | double | null    | The opacity of the breadcrumb background. |

## Examples
###### (*Basic Breadcrumb*)

```xml
<FML>
    <HEADER>
        <BREADCRUMB />
    </HEADER>
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/breadcrumb-example1.xml)

*Note: Since breadcrumb keeps track of your navigation history within the FML app, and the examples are only 1 depth, you will only see 1 crumb. To illustrate the breadcrumbs better here is what a navigation with a depth of 4 looks like:
![Breadcrumb Example](https://fml.dev/images/docs/breadcrumb.png)

## Other Widgets You May Find Useful:
- [`HEADER`](./Header)
- [`FOOTER`](./Footer)

