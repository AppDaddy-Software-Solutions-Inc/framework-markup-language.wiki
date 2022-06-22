

### Overview
The `ITEM` widget creates a menu tile in the template model of [`MENU`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Menu-Widget)

##### Table Of Contents
- [Overview](#overview)
    - [Table Of Contents](#table-of-contents)
- [Attributes](#attributes)
- [Examples](#examples)
      - [View](#view)
      - [Model](#model)
- [Restrictions and Caveats](#restrictions-and-caveats)
    - [Parent:](#parent)
    - [Child(ren):](#children)

### Attributes
| Name            | Type   | Req |
|-----------------|--------|:---:|
| title/prompt    | String |     |
| subtitle        | String |     |
| url             | URL    | ✔️ |
| fontsize        | double |     |
| fontcolor       | Color  |     |
| icon            | Icon   |     |
| iconsize        | Double |     |
| iconcolor       | Color  |     |
| iconopacity     | Double |     |
| backgroundimage | URL    |     |
| backgroundcolor | Color  |     |

### Examples
###### View
![Items within a Menu](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/ITEM-mobile.png)

###### Model
```xml
    <MENU>
		<INCLUDE url="TEST-HEADER" />
		<INCLUDE url="TEST-FOOTER"/>
    
		<ITEM title="Grid Test"         subtitle="Jeff's Test Grid 1" 		icon="build" 		url="GRID?template=GRID-1"/>
		<ITEM title="ECSANDY Grid"      subtitle="Steve's Test Grid 1" 		icon="build" 		url="GRID?template=ECSANDY"/>
		<ITEM title="Forms"             subtitle="Forms List"         		icon="build" 		url="LIST?template=LIST-2"/>
		<ITEM title="Dashboard Test"    subtitle="Test Dashboard"   		icon="build" 		url="DASHBOARD?template=DASHBOARD-1"/>
		<ITEM title="Canvas Test"          	subtitle="Test Canvas"   			icon="build" 		url="CANVAS?template=CANVAS-1&amp;page_title=Test-Canvas"/>
		<ITEM title="Charts Test"       subtitle="Test Charts" 				icon="insert_chart" url="MENU?template=MENU-CHART"/>
		<ITEM>
			<PADDING all='20'>
				<ICON icon='category' color='black' opacity='0.7' />
			</PADDING>
			<TEXT color='blue'>Custom Menu Item</TEXT>
		</ITEM>
		<ITEM title="Speech to Text"	subtitle="Input Speech Output Observable Text"	icon="mic" 	url="CANVAS?template=TEST-SPEECHTOTEXT"/>
    </MENU> 
```

### Restrictions and Caveats 

> `ITEM` has min/max dimensions so that [`MENU`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Menu-Widget) can arrange the tiles in a responsive menu, QA testing recommended for extensive `ITEM` tiles.

##### Parent:
[`MENU`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Menu-Widget) is the only parent of `ITEM`.

##### Child(ren):
`ITEM` can be built without children using its specific attributes **or** with children overriding all attributes and building out the children inside the tile confines.
