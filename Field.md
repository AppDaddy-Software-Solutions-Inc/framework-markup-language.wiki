## **&lt;FIELD/>** : [FormField](./FormField)

The **&lt;FIELD/>** widget is used to create a [&lt;FORM/>](./Form) field. The field is hidden unless it is backed by a [plugin](./Package) package. 

## Attributes :: [FormField](./FormField) (inherited attributes)
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| plugin | String |  | If specified, the field is created as a [`PLUGIN`](./Plugin) as `plugin="<pkgName>.<className>(p1, p2, ...)` where `<pkgName>` is the `id` of the [`PACKAGE`](./Package), `<className>` is the class of the Statefull or Stateless widget and `(p1, p2, ... pn)` are the parameters passed to the class when it is created. Note: All parameters must be passed in order and be of the same type including named and optional parameters.| |

## Examples

###### Example #1 : A field with a user defined plugin

```xml
<FML title="PLUGIN (example1)" linkable="true" keywords="package pkg plugin field" layout="column">
  
  <PKG id="pkg1" url="/plugins/my_plugin_package.evc" name="package:my_plugin_package/main.dart"/>  

    <FORM>
    <!-- Custom Function Example -->
    <TEXT id="t1" value="=pkg1.MyFunctions.sayHello('Cruel World')"/>
    <BUTTON label="Click Me" onclick="t1.set(pkg1.MyFunctions.sayGoodbye('Cruel World'))"/>

    <!-- Custom Widget -->
    <WIDGET id="w1" plugin="pkg1.MyWidget({$id},{$get},{$set})"/>  

    <!-- Custom Form Field Control -->
    <TEXT id="t2" value="{f1.value}"/>
    <FIELD id="f1" plugin="pkg1.MyField({$id},{$get},{$set})" value="999"/>  
  </FORM>
  
</FML>
``` 

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/plugin-example1.xml)


### Other Pages You May Find Useful:
- [`ALARM`](./Alarm)
- [`FORM`](./Form)
- [`PACKAGE`](./Package)
- [`PLUGIN`](./Plugin)
- [`SELECT`](./Select)
- [`TYPEAHEAD`](./Typeahead)