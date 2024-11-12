Widgets are the building block of ***Framework Markup Language***. Every page, or [template](./Fml), is composed of a hierarchy of widgets that collectively define the UI and make up the ***Widget Tree***. 

Templates typically start and end with the [&lt;FML/>](./Fml) widget and use [xml](https://en.wikipedia.org/wiki/XML) language syntax.

### Widget Elements

Each widget ***element*** has an opening "<b>&lt;</b>" tag, a ***name*** and closing "<b>&gt;</b>" tag. The widget ***name*** is always **uppercase**.

For example, the [&lt;BOX/>](./Box) widget, in its simplest case, would be defined in markup as

```xml
<BOX/>
```

If the widget has one or more children, the tag's ***name*** is defined before and after its children.
 
For example, lets assume we want to place [&lt;TEXT/>](./Text) in the [&lt;BOX/>](./Box) from the example above. That might look something like:

```xml
<BOX>
  <TEXT value="hello world"/>
</BOX>
```

Notice that in this example, [&lt;TEXT/>](./Text) has a single ***attribute*** called ***value***. That takes us to our next topic, widget ***attributes***.

### Widget Attributes

Widget attributes are used to customize the widgets appearance, state, and interaction with other widgets. 

Attributes are always defined using **lowercase**. This avoids conflicts with ***elements*** with similar names and makes the code more readable.

Attribute values are somewhat restrictive in that only one attribute by the same name can be defined for the element to which it applies. Attribute values are also restrictive in that special characters cannot be used unless they are [escaped or encoded](https://en.wikipedia.org/wiki/Escape_character). 

One workaround is this rule is to define the ***attribute*** as an ***element*** and wrap its value using the [cdata](https://en.wikipedia.org/wiki/CDATA) contruct. This is especially useful for attributes that contain one or more special characters.

For example, from the example above, the [&lt;TEXT](./Text) widget's ***value** could also be written defining ***value** as an ***element*** as follows:
```xml
<BOX>
  <TEXT>
     <value>hello world</value>
  </TEXT>
</BOX>
```

or define its ***value*** as an ***element*** and wrap the contexts in [cdata](https://en.wikipedia.org/wiki/CDATA) as follows:

```xml
<BOX>
  <TEXT>
    <value><![CDATA[hello & world]]></value>
  </TEXT>
</BOX>
```
