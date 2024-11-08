## &lt;MENU/> : [&lt;BOX/>](./Box)

The &lt;MENU/> widget is used for naviagtion between pages. Menu's are made up of one more menu [&lt;ITEM/>](./MenuItem)'s. Menus can be static or dyanmic. Dynamic menu's define a single ***prototype*** [&lt;ITEM/>](./MenuItem) and a [data source](./DataSource). 

Each &lt;ITEM/> created in the menu has its own unique [scope](./Databinding-Basics). This allows widgets within the each &lt;ITEM/> to have similar **id**'s to widgets defined in other &lt;ITEM/>'s.

## Attributes
| Name            | Type   | Req |
|-----------------|--------|:---:|
| color           | Color  |     |

## Examples

###### Example #1 : a simple menu with 3 static [&lt;ITEM/>](./MenuItem)'s

![img](https://pad.fml.dev/examples/menu-example1.png)

```xml
<MENU color="transparent">
   <ITEM title="Edit"     subtitle="Menu" icon="build" url="assets/templates/examples/menu-example1.xml"/>
   <ITEM title="Settings" subtitle="Menu" icon="settings" url="assets/templates/examples/menu-example1.xml"/>
   <ITEM title="Google"   subtitle="Link" icon="insert_link" url="https://google.com"/>
</MENU> 
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/menu-example1.xml)

###### Example #2 : a dynamic menu tied to a [data source](./DataSource) and a prototype [&lt;ITEM/>](./MenuItem)

![img](https://pad.fml.dev/examples/menu-example2.png)

```xml
<TESTDATA id="db1" rows="50"/>
<MENU color="red" data="db1">
  <ITEM title="{db1.data.first} {db1.data.last}" subtitle="Click to View" icon="person" url="http://xxx.com?person={db1.data.first}{db1.data.last}"/>
</MENU> 
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/menu-example2.xml)

### Other Documentation You May Find Useful
- [`<ITEM/>`](./MenuItem)
- [`<LINK/>`](./Link)

