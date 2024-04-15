## BUSY : [ViewableWidget](./ViewableWidget)

The [`BUSY`](./Busy) widget expands to fill an area with a transparent box and a loading spinner. [`BUSY`](./Busy) is a purely a visual widget designed to notify a user that an action is in progress. [`BUSY`](./Busy) can take children and will put them in a [`STACK`](./Stack).

#### Restrictions:
- [`BUSY`](./Busy) will block interaction with its underlying siblings if in a stack, and therefore must always be set correctly.
- [`BUSY`](./Busy) will expand to fill its parent.

## Attributes (if part of a parent `FORM`)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| size | int | 20 | The size of the busy spinner.|
| color | color | THEME.primary | The color of the busy spinner.|
| modal | bool    | false | Creates a barrier to prevent users from clicking through the busy spinner. |

## Examples

An XML example of a [`BUSY`](./Busy) being set by requesting data from a [`GET`](./Post) datasource. It is important we remember to handle removal of busy with all possible occurrences for a widget.
 
###### (*fig. a*)
```xml
<FML title="BUSY (example1)" linkable="true">
  <GET id="get1" autoexecute="false" url="testurl.com" onsuccess="b1.visible.set(false);" onfail="b1.visible.set(false);toast('Data Load Failed');"/>
  <BOX center="true" layout="stack">
    <BUTTON label="click to load data" onclick="b1.visible.set(true);wait('2s');get1.start();"/>
    <BUSY id="b1" visible="false" modal="true"/>
  </BOX>
</FML>
```
![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/busy-example1.xml)

###### (*img. a*)
![Busy Example](https://fml.dev/images/docs/BUSY-figa.png)


## Other Widgets You May Find Useful:
- [Button](./Button)
- [Datasources](./Datasources)

