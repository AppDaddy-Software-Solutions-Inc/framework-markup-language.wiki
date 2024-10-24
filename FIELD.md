## **&lt;FIELD/>** : [FormField](./FormField)

The **&lt;FIELD/>** widget is used to create a [field](./FormField) within a [&lt;FORM/>](./Form). 

The **&lt;FIELD/>** is **hidden** unless it is backed by a [plugin](./Package) package. 

Unlike other **hidden** [form field](./FormField)'s, the **&lt;FIELD/>** widget will always post when the [&lt;FORM/>](./Form) is **submitted**.

## Attributes :: [FormField](./FormField) (inherited attributes)
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| plugin | String |  | If specified, the field is created from the [&lt;PLUGIN/>](./Plugin) using **plugin="<pkgName>.<className>(p1, p2, ...)** where **<pkgName>** is the **id** of the [&lt;PACKAGE/>](./Package), **<className>** is the class of the statefull or stateless widget and **(p1, p2, ... pn)** are the parameters passed to the class when it is created. <br><br>Note: All parameters must be passed in order and be of the same type including named and optional parameters.| |

## Examples

###### Example #2 : A form with 2 hidden fields and an input.

```xml
 <FORM>
    <FIELD id="f1" value="1"/>	
    <FIELD id="f2" value="2"/>
    <INPUT id="f3"/>	
 </FORM>	
``` 


###### Example #2 : A field with a user defined plugin

```xml
 <FORM>
    <!-- Custom Function Example -->
    <TEXT id="t1" value="=pkg1.MyFunctions.sayHello('Cruel World')"/>
    <BUTTON label="Click Me" onclick="t1.set(pkg1.MyFunctions.sayGoodbye('Cruel World'))"/>

    <!-- Custom Widget -->   
    <TEXT id="text" value="This is what shows in the red box. get('text') is called from within the dynamic widget."/>    
    <WIDGET id="w1" plugin="pkg1.MyWidget({$id},{$get},{$set})"/>	

    <!-- Custom Form Field Control -->
    <TEXT id="t2" value="{f1.value}"/>
    <FIELD id="f1" plugin="pkg1.MyField({$id},{$get},{$set})" value="999"/>	
  </FORM>	
``` 

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/plugin-example1.xml)


### Other Pages You May Find Useful:
- [`ALARM`](./Alarm)
- [`FORM`](./Form)
- [`PACKAGE`](./Package)
- [`PLUGIN`](./Plugin)
- [`SELECT`](./Select)
- [`TYPEAHEAD`](./Typeahead)