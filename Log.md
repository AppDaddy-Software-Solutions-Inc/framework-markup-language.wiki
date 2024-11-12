## &lt;LOG/> : [DataSource](./DataSource)

The &lt;LOG/> widget is a purely functional widget that manages the system and session logs.

## Usage
- For reading, writing and exporting to the session log

#### Ideals:

#### Restrictions:

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| id    | string   | | The id of the widget used for databinding. |
| value  | int  | | The value of the variable, can be an eval that returns a value. |
| onchange  | string | | A string of events that will execute AFTER the value has changed. |
| global | bool | false | Sets if the var is accessible across all templates. |

## Examples

###### Example #1
A `VAR` being set by a `FORM`s `oncomplete`, and `ICON` returning a color based on that value. 
```xml
<LOG id="log"/>
	
<BOX border="all" bordercolor="red" borderradius="15" expand="false" width="350" pad="10" center="true">
  <TEXT size="20" label="System Log"/>
  <RADIO id="format2" layout="row" value="html">
    <OPTION value="html"  label="HTML"/>
    <OPTION value="csv" label="EXCEL"/>
  </RADIO>
  <ROW center="true">
      <BUTTON type="outlined" onclick="log.export('{format2}',false)" pad="20">
	  <ICON icon="download" size="24"/>
	  <TEXT size="14" label="Partial"/>
      </BUTTON>
      
      <BUTTON type="outlined" onclick="log.export('{format2}',false)" center="true" width="100">
          <ICON icon="download" size="24"/>
	  <TEXT size="14" label="Full"/>
      </BUTTON>

      <BUTTON type="outlined" onclick="log.clear()" center="true" width="100">
          <ICON icon="delete" size="24"/>
          <TEXT size="14" label="Clear"/>
      </BUTTON>
   </ROW>
</BOX>
```

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/log-example1.xml)

## Other Widgets You May Find Useful:
- [Data Binding](./Databinding)
- [Events](./Event)
