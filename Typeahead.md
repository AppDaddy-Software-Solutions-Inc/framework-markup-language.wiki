## **&lt;TYPEAHEAD/>** : [FormField](./FormField)

The **&lt;TYPEAHEAD/>** widget creates a dropdown that contains one or more [&lt;OPTION/>](./Option)'s.

A **&lt;TYPEAHEAD/>** can be either static or dynamic. Static **&lt;TYPEAHEAD/>**'s list all possible [**&lt;OPTION/>**](Typeahead-Option)'s as children of the **&lt;TYPEAHEAD/>**. Dynamic **&lt;TYPEAHEAD/>**s are created by defining a single prototype [**&lt;OPTION/>**](Typeahead-Option) and using the **&lt;TYPEAHEAD/>**'s **data** attribute to tie it to a [**datasource**](./DataSources).



#### Restrictions:
- If populating the **&lt;TYPEAHEAD/>** from a Datasource using `data=` ensure to have exactly one [&lt;OPTION/>](./Option) child with bindings matching the data.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| tags   | string   |      | A comma separated list of tags to use when searching |
| data | string   |      | The Datasource that populates the `OPTION` | |
| width    | int   |      | The width of the select. The default is the size of the largest `OPTION` child | |
| allowinput | bool |  false  | If an enterable query is able to be added as a value option upon pressing enter. | |

## Examples
###### (*fig. a*)
A `TYPEAHEAD` populated by [`DATA`](./Datasources#Data) Datasource that is searchable
```xml
<FML>
  <GET id="MONTHS" url="https://pad.fml.dev/templates/examples/data/monthdata.xml"/>
    <BOX center="true">    
        <COL center="true">
             <TEXT value="Simple Typeahead"/>        
             <TYPEAHEAD id="monthselector" data="MONTHS">
                <OPTION value="{data.month}" label="{data.month}">
                  <TAG value="{data.num}"/>
                  <TAG value="{data.month}" type="startswith"/>
               </OPTION>                
            </TYPEAHEAD>
        </COL>
    
    </BOX>
</FML>
```
###### (*img. a*)
![Example](https://fml.dev/images/docs/typeahead.gif)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/typeahead-example1.xml)

## Other Widgets You May Find Useful:
- [`FORM`](./Form)
- [`INPUT`](./Input)
- [`CHECKBOX`](./Checkbox)
- [`RADIO`](./Radio)
- [`SELECT`](./Select)
- [Datasources](./Datasources)

