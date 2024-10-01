## **&lt;MENU/>** : [**&lt;BOX/>**](./Box)

The `MENU` widget displays a responsive full screen tiled menu. 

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

