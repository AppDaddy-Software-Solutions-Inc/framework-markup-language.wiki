## Overview

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Welcome to the About section of AppDaddy Software Inc.'s `Flutter Markup Language`! Here you will find an in depth overview detailing the features and uses of the `FML` package, an all-in-one solution to rapid cross-platform development!

#### Table Of Contents

- [Overview](#Usage)
  - [Tier-1](#ideals)
  - [Tier-2](#restrictions)
  - [Tier-3](#ideals)
- [Examples](#examples) 
  - [fig. a](#figa) 
  - [fig. b](#figb)


The `FML` package is built on 3 fundamental tiers that address a gap in function with current markup languages: 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **1) A simple and highly-customizable framework for all platforms.**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **2) An easy-to-use databinding system with high-level functionality.**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **3) A singular interface for accessing, manipulating, displaying, and  storing data in real time.**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; These tiers are encompassed by `FML's` fundamental building blocks called [Widgets](). [Widgets]() have been meticulously designed and chosen to allow a user to build any application they need, while maintaining simplicity and ease of use. These widgets are defined by an easy-to-understand language called `Flutter Markup Language` using xml syntax, which is interpreted **on any platform desired,** and can be connected to any existing backend to tie it all together. `FML` templates can be built on any text editor, IDE, or on `FML GUI`, our drag and drop GUI (in development) for rapid deployment.

<br/>
<br/>

### Tier 1: Flutter Markup Language, the FML Interpreter, and All-Platform Development

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `Flutter Markup Language` is a custom language interpreted by the `FML Interpreter`. `FML` files use the popular .xml syntax for familiarity and ease of use. **The language is then interpreted by the `CORE-Engine` to be used across all platforms with a single template,** requiring no repeated work for each platform of deployment. For users that are comfortable with `FML`, they can create individual templates to be used on specific platforms, or create reactive components within a single template, displaying differently to the end-user based on the platform of choice.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The structure of `Flutter Markup Language` is broken down into [Widgets](). Each widget then can have its own [PARENT]() and/or [CHILD]() widget, which make up the widget tree. The highest level of each tree or "page" as the user will see it, is the [Template](). **The Widget tree defines both the Layout of the page, as well as the SCOPE of the [Databinding](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databinding-Basics).** If a user defines a block of [TEXT](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Text) within a [CARD](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Card), the [TEXT](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Text) is the child of the [CARD](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Card), and therefore will be displayed within the card during layout. If the [TEXT](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Text) has no children, it will also be the end of the widget tree's branch. **This system allows for a few lines of CORE-Lang to replace pages of traditional languages**, all while maintaining a visual structure that is consistent with the rendered UI.

  `Flutter Markup Language` uses xml syntax with custom elements to maintain familiarity. A widget in `FML` is created as an Xml Element, which can have attributes/properties, and other widgets as children. **Allowing the customized widget to be manipulatable, interactive, and stylized.** These widgets can be used to display anything, from [layouts](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Positioning-Basics) of aesthetic elements, custom ['forms'](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Form) to be saved by a user, to complex [Charts](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart) and [Tables](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Table) with thousands of data points. These data points, as well as the attributes of each widget can be bound to and manipulated using our [Databinding](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databinding-Basics) system to handle both the data and the UI responses.

<br/>
<br/>

### Tier 2: Databinding, Manipulation, and The Reactive Framework

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; One of the most powerful aspects of `Flutter Markup Language` is **its ability to manipulate and bind to all data sources.** Data sources can include any [Widget's]() attribute, property, returned data from a [Databroker](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker), and custom defined data using [VARs](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Var), [evals](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Eval), and [events](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Event). [Databinding](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databinding-Basics)  is a simple solution allowing two way flow of data. Bindings use a defined [scope]() to access and broadcast data defined by [widgets](), to then bind or notify other widgets of changes. This ease-of-use system can define, retrieve, evaluate, and manipulate its bound data using CORE-Langs [event](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Event) driven methods and [evaluation](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Eval) function in both upstream and downstream bindings.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The system central to FML's reactive UI and live data manipulation is FML's event driven system. Events are trigger-based, and execute in the order in which they are defined. Events such as [set()](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Event) can set any attribute to a users choice when it is triggered. **This can allow for manipulation such as changing the color of a button when clicked, sizing a widget based on an interaction, or altering data to be saved vis [POSTBROKER](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Postbroker).** Other events like [alert()](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Event) allow for custom alerts to be shown to a user based on a triggers such as incoming data, invalid fields, user interactions and more. In all there are over 24 [EVENTS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Event) that serve a multitude of common and case-specific scenarios, encompassing nearly every situation a user could run into. For a full list of events, please visit the [EVENT](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Event) page.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; To further extend `FML's` data manipulation capabilities, `Flutter Markup Language` uses an evaluation function, or [eval()](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Eval), to allow a user to perform complex functions, if/if else statements using ternary expressions, and mathematical operations. [Evals()](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Eval), along with custom defined variables (or [VAR](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Var) widgets), can be strung together and bound to. **This allows a user to preform near endless data and UI manipulation in real time.** [Eval()](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Eval) also contains its own custom functions such as round(), contains(), truncate() to name a few. A full list of these functions including how to use [eval()](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Eval) can be found [here](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Eval).

<br/>
<br/>

### Tier 3: Data Display, Brokers, and Data UI Widgets

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The final tier that `Flutter Markup Language` is built on is the display of complex data sources in only a few lines of `FML`. Returned data and Posted data in `FML` are defined by the [Databroker](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker) and [Postbroker](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Postbroker) widgets. **These sources can function both online or offline, allowing data to persist and save regardless of connectivity.** The [Databroker](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker) widget returns data from an input source. **These sources include both network, local and hardware data such as: [API's: http(s)](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker), [MQTT](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/MQTT), [GPS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/GPS), [NFC](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/NFC), [BIOMETRICS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/BIOMETRICS), [SQL](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/SQL), [BARCODES](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/BARCODE), [BEACONS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/BEACON) and more!** Retrieving and utilizing these sources can be done in a single line of code `<DATABROKER id="my_id" url="MY URL HERE"/>` and interpreted in multiple formats, the default being xml. To further extend [DATABROKER](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker), operations can be performed on incoming data sets before they are bound such as [FILTER](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Filter), [PIVOT](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Pivot), [SORT](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Sort), and [CALC](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Calc). The [DATABROKER](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker) will then listen to its source, updating as the data changes in real time!

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **[DATABROKER](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker) data can also be dynamically displayed using our interactive [Data UI]() widgets such as [CHART](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart), [TABLE](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Table), and [LIST](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/List).** These specialized widgets will allow for a user to define a prototype "[widget]()" such as an [ITEM](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Item) for a [LIST](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/List), or [DATACOLUMN](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/datacolumn) for a [TABLE](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Table). This item can then be bound to the field name, and will iterate through every row of data until the widget has been populated to the users specifications. For example a paged datatable with 1000 rows can be produced in 15 lines of `Flutter Markup Lanuage`, while maintaining its ability to sort, resize, interact, display, and update data to the user. This is the power and efficiency `Flutter Markup Lanuage` brings and it works for all devices and platforms from a single template!

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Conversely for saving data, we use the [POSTBROKER](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Postbroker) widget as easily as we use the [DATABROKER](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker). The [POSTBROKER](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Postbroker) will automatically create a posting body based on [FORMFIELD](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Form) widgets within a [FORM](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Form). These widgets can also be used to populate a form from a [DATABROKER](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker) for both editing and displaying in the same page! **[POSTBROKER](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Postbroker) widgets can build a posting body automatically using `.json` or `.xml` format, as well as building user-defined posting bodies for complex interactions between fields and multiple brokers.** The body can be built and form saved using all-encompassing events such as `onclick="complete()"`, or more targeted events such as `post()`. When a device is offline, [Postbrokers](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Postbroker) can save data locally with little to no extra work!

<br/>

*****

<br/>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; For examples of the languages simplicity, as well as screenshots of its expected output, [continue reading]() ! For more in depth information on each piece of the `CORE` package, as well as descriptions of each widget and functional examples of `CORE-Lang`, please visit the [Home](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Home) page for links to each item. 

<br/>


<br/>










## Examples

<br/>

Of course, we have to start with displaying 'Hello World'. But lets make it look a bit better... Remember, [template](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Template)  tags need to surround everything within your template!

<br/>
<br/>

```xml
<TEMPLATE>

        <TEXT value="Hello World" size="20" color="blue" bold="true"/>

</TEMPLATE>
```

<br/>

Lets go a lot further, but not much in terms of workload. Lets create scrollable list returned from a databroker? It's as easy as 4 widgets! The LIST, The ITEM, the TEXT, and of course, the [DATABROKER].

<br/>
<br/>

```xml
<TEMPLATE>
<DATABROKER id="data" url=""/>
  <LIST databroker ="data">
    <ITEM/>
        <TEXT value="{country}" size="15" color="blue"/>
    <ITEM/>
  </LIST>
</TEMPLATE>
```
###### (*fig. b*)

Now lets say we want to make sure Canada is always red, we just have to add an inline eval(). Lets give it an icon as well!

```xml

<TEMPLATE>
<DATABROKER id="data" url=""/>
  <LIST databroker ="data">
    <ITEM/>
        <ICON icon="globe" visible="eval('{country}'=='Canada')">
        <TEXT value="{country}" size="15" color="eval('{country}'=='Canada'?'red':'blue')"/>
    <ITEM/>
  </LIST>
</TEMPLATE>
```
###### (*fig. a*)


Now we can make this example interactive, taking the user to the page that each country is on. There are many interaction widgets, but we can do it simply with a LINK. Here we introduce our first event, as well as our first trigger attribute.

```xml
<TEMPLATE>
<DATABROKER id="data" url=""/>
  <LIST databroker ="data">
    <ITEM/>
      <LINK onclick="open('mycountryurl/{country}', 'true')">      
        <ICON icon="globe" visible="eval('{country}'=='Canada')">        
        <TEXT value="{country}" size="15" color="eval('{country}'=='Canada'?'red':'blue')"/>
      <LINK>
    <ITEM/>
  </LIST>
</TEMPLATE>
```
###### (*fig. b*)

We can even change some items to allow the user to save their own country automatically on a FORM page:

```xml
<TEMPLATE>
<POSTBROKER id="data" url="" body="ROW"/>
  <FORM>              
     <INPUT value="" size="15" onchange="complete()"/>
  </FORM>
</TEMPLATE>
```

<br/>
<br/>

It's that simple! The aesthetics and complexity of each page can be scaled nearly infinitely to meet each users needs and preferences. To learn more, visit [Core Home]()!


<br/>
<br/>
<br/>