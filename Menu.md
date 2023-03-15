

### Overview
The `MENU` widget displays a responsive full screen tiled menu. 

##### Table of Contents <!-- omit in toc -->
- [Attributes :: VisibleWidget (inherited attributes)](#attributes--visiblewidget-inherited-attributes)
  - [Item Attributes](#item-attributes)
  - [Usage](#usage)
  - [Ideals:](#ideals)
  - [Restrictions](#restrictions)
  - [Examples](#examples)
  - [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Attributes :: [VisibleWidget](./VisibleWidget) (inherited attributes)

| Name            | Type   | Req |
|-----------------|--------|:---:|
| title           | string |     |
| data            | string |     |
| color           | Color  |     |

### Item Attributes

| Name            | Type   | Req |
|-----------------|--------|:---:|
| url             | URL    | ✔️ |
| title           | string |     |
| subtitle        | string |     |
| icon            | icon   |     |

### Usage
You can manually create each `MENU`'s `ITEM` child(ren) or you can iterate through a single `ITEM`, binding the values from a [Datasource](./Datasources.) assigned to `MENU`s `data=` attribute.

### Ideals:
- Use a `MENU` when you want to easily build a dedicated way to navigate to various unrelated sections of the application, often `MENU` is utilized right at the beginning of an application or within a modal that the user opens when they wish to navigate elsewhere.

### Restrictions
- `MENU` may only have `ITEM` children.
- Opening an internal template with the relative url will add it to the [Navigation](./Navigation) stack but a full url will open in your device browser. 

### Examples

![Menu w/ Hardcoded Items](https://fml.dev/images/docs/menu.png)

```xml
<FML>
    <!-- Image Background -->
    <!-- <IMAGE url="/resources/images/menu-bg.png" height="100%"/> -->
    <MENU color="transparent">
        <ITEM title="Edit" subtitle="Menu" icon="build" url="main.xml"/>
        <ITEM title="Settings" subtitle="Menu" icon="settings" url="main.xml"/>
        <ITEM title="Google" subtitle="Link" icon="insert_link" url="https://google.com"/>
    </MENU> 
</FML>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/menu-example1.xml)

### Other Widgets You May Find Useful
- [Datasources](./Datasources)
- [`COLUMN`](./COLUMN)  
- [`ROW`](./Row)
- [`LIST`](./List)  
- [`LINK`](./Link)  
- [`BUTTON`](./Button)  

