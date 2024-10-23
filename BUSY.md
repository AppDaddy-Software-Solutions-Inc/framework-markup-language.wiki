## **&lt;BUSY/>** : [**ViewableWidget**](./ViewableWidget)

The &lt;BUSY/> widget expands to fill an area with a transparent box and a loading spinner. &lt;BUSY/> is a purely a visual widget designed to notify a user that an action is in progress. &lt;BUSY/> can have children. The default child layout is [&lt;STACK/>](./Stack)

[`BUSY`](./Busy) will expand to fill its parent.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| size            | int    | 32      | The size of the busy spinner. |
| color           | color  |         | The [**color**](Colors) of the busy spinner. |
| modal           | bool   | false   | Creates a modal barrier to prevent users from clicking through the busy spinner. |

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

