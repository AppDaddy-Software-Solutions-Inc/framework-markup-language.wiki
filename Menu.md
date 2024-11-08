## &lt;MENU/> : [&lt;BOX/>](./Box)

The &lt;MENU/> widget is used for naviagtion between pages. Menu's are made up of one more menu [&lt;ITEM/>](./MenuItem)'s. Menus can be static or dyanmic. Dynamic menu's define a single ***prototype*** [&lt;ITEM/>](./MenuItem) and a [data source](./DataSource). 

Each &lt;ITEM/> created in the menu has its own unique [scope](./Databinding-Basics). This allows widgets within the each &lt;ITEM/> to have similar **id**'s to widgets defined in other &lt;ITEM/>'s.

## Attributes
| Name            | Type            | Default | Description | Req      |
|-----------------|-----------------|---------|-------------|----------|
| color           | [color](Colors) |         | The color of the menu background

## Examples

###### Example #1 : a simple menu with 3 static [&lt;ITEM/>](./MenuItem)'s

![img](https://pad.fml.dev/templates/examples/menu-example1.png)

```xml
<MENU>
   <! default item layouts -->
   <ITEM title="Fml"      subtitle="Menu" icon="appdaddy" url="https://fml.dev"/>
   <ITEM title="Settings" subtitle="Menu" icon="settings" url="assets/templates/examples/menu-example1.xml"/>

   <! custom item layout -->
   <ITEM url="https://google.com">
      <IMAGE url="images/google.png"/>
   </ITEM>
</MENU> 
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/menu-example1.xml)

###### Example #2 : a dynamic menu tied to a [data source](./DataSource) and a prototype [&lt;ITEM/>](./MenuItem)

![img](https://pad.fml.dev/templates/examples/menu-example2.png)

```xml
<TESTDATA id="db1" rows="50"/>

<MENU id="m1" data="db1"> 
  <ITEM color="white, #00FF0055" onclick="profile.open();" title="{data.first} {data.last}" subtitle="Click to View" icon="person" iconcolor="={this.selected} ? 'green' : '{THEME.primary}'"/>
</MENU> 
  
<MODAL id="profile" width="250" height="250" draggable="true" title="{m1.selected.first}' Profile" bordercolor="red">
    <ICON value="person" size="100" color="green"/> 
    <TEXT value="First Name: **{m1.selected.first}**"/>    
    <TEXT value="Last Name: **{m1.selected.last}**"/>    
</MODAL> 
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/menu-example2.xml)

### Other Documentation You May Find Useful
- [`<ITEM/>`](./MenuItem)
- [`<LINK/>`](./Link)

