Widgets are the building block of ***Framework Markup Language***. 

Every page, or [template](./Fml), is composed of a hierarchy of widgets that collectively define the UI and make up the ***Widget Tree***. Everything in ***Framework Markup Language*** is a ***widget***, be it for display, connectivity, data retrieval or manipulation.

Templates typically use the [&lt;FML/>](./Fml) widget as the primary parent widget and are coding using valid [xml](https://en.wikipedia.org/wiki/XML) syntax.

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

For example, if we wanted to display ***hello & world***, we could encode its as:
 
```xml
<BOX>
  <TEXT value="hello &amp; world"/>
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

### Widget References

Every widget in ***Framework Markup Language*** has an ***id***, either defined as an ***attribute*** in markup, or automatically assigned by the system.

The ***id*** is case sensitive, must start with a letter, and contain only ***letters***, ***numbers*** or the ***underscore (_)*** character. This is important in order to avoid contention with [binding](./DataBinding) syntax. 

For example, lets assume we wanted to refer to the box as ***box1***. That would be accomlished in markup as follows:
 
```xml
<BOX id="box1" color="red">
  <TEXT value="hello world"/>
</BOX>
```

Widget ***id***'s must be unique within their respective [scope](./Scope). If duplicate ***id***'s are detected, an error will be written to the console and to the [log](./Log) warning the developer.

Widget ***id***'s are used in [data binding](./DataBinding) for controlling the appearance and function of the widget.

## Other Widgets You May Find Useful:
- [Scope](./Scope)
- [Data Binding](./DataBinding)
- [Evaluations](./Evaluations)
- [Events](./Events)

