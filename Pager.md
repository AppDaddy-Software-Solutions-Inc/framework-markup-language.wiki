## Overview

The [`PAGER`](./Pager) widget with `PAGE`s creates a paged layout allowing the user to flip between pages. At the bottom is a page indicator which also serves as a way to navigate, pages can be navigated by events as well.

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Bindables](#bindables)
- [Children](#children)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
Pages are really nice for separating sections in a intuitive and definitive way, unlike scrolling the pages snap themselves into view so aside from the animation there is no in between. This can be a convenient solution to having multiple screens within the same template while maintaining clarity for the user.

#### Ideals:
- Use pager as layout tool to section out larger templates convenient to the user

#### Restrictions:
- Pager allows the user to go back and forward, if you need a solution that does not allow the user to go back consider programmatically hiding sections or using multiple templates and manipulating the [`NAVIGATION`](./Navigation) stack

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id  | string   | null   | The id of the pager used for calling the `page()` event.  | ✔ |
| visible | string  | 'false'  | The type of form being used.| |
| pager | bool  | true  | Shows/Hides the dots page indicator on the bottom | |
| initialpage | int  | 1  | The page to start on when the template is opened | |

## Bindables
| Name            | Type   | Default | Description |
|-----------------|--------|---------|-------------|
| currentpage  | int   | null   | The current page the user is flipped to. 

## Children
`PAGER` contains `PAGE`s which acts as a wrapper around the content, see examples below

## Examples

###### (*fig. a*)
A [`FORM`] with multiple [PAGE] widgets and a button that calls the second page.   
```xml

```

###### (*img. a*)
![Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/PAGE-figa.png)

## Other Widgets You May Find Useful:
- [`FORM`](./Form)
- [`PAGER`](./Pager)
- [Events](./Event)

