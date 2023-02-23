## Overview

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To start, we are going to build a reproduction of the [Flutter Counter App](https://medium.com/flutter-community/flutter-understanding-counter-app-ca89de564170). This is a simple application, but it satisfies the criteria for databinding, layout, and responsiveness. This sample template will connect all of the basics from [Databinding Basics](./Databinding-Basics) and [Layout Basics](./Layout-Basics) to form a simple functioning template.

<br/>
<br/>

## Layout

First, we start by creating the [`TEMPLATE`](./Template). As best practice, we give it a `version` number and `title`.

<br/>

```xml
<FML version="1.0" title="Counter-Page">
</FML>
```

<br/>
<br/>

Next, we will look at the [layout](./Layout-Basics) requirements. There is a [`HEADER`](./Header) with a title at the top, an elevated [`BUTTON`](./Button) in the bottom right with an [`ICON`](./Icon), and [`TEXT`](./Text) with the counter below it in a [`COLUMN`](./Column) in the center. Lets start with the outer body. We need a [`CENTER`](./Center) column, and a [`POSITION`](./Stack)ed [`BUTTON`](./Button).

<br/>

```xml
<FML version="1.0" title="Counter-Page">
     <CENTER>
          <COL>
          </COL>
     </CENTER>
     <POS bottom="10" right="10">
     </POS>
</FML>
```

<br/>
<br/>

Lets then add the [`HEADER`](./Header) with centered [`TEXT`](./Text).

<br/>

```xml
<FML version="1.0" title="Counter-Page">
     <HEADER>
          <CENTER>
                <TEXT value="FML Demo Home Page"/>
          </CENTER>
     </HEADER>
     <CENTER>
          <COL>
          </COL>
     </CENTER>
     <POS bottom="10" right="10">
     </POS>
</FML>
```

![Header With Centered Text](https://fml.dev/assets/images/docs/first-template-1.png)

<br/>
<br/>

And now the remaining [`TEXT`](./Text) for the [`COLUMN`](./Column), the [`BUTTON`](./Button), and add our alignment attributes to position the children within the [`COLUMN`](./Column).

<br/>

```xml
<FML version="1.0" title="Counter-Page">
     <HEADER>
          <CENTER>
                <TEXT value="FML Demo Home Page"/>
          </CENTER>
     </HEADER>
     <CENTER>
          <COL center="true">
               <TEXT value="You have pushed the button this many times:"/>
               <TEXT value="0"/>
          </COL>
     </CENTER>
     <POS bottom="10" right="10">
          <BTN>
          </BTN>
     </POS>
</FML>
```

![Remaining Text](https://fml.dev/assets/images/docs/first-template-2.png)

<br/>
<br/>

Now, we need to note that we require an `id` for the [`TEXT`](./Text), as it is the only item that we will be manipulating with [events](./Event) and [databinding](./Databinding-Basics), as well as an `onclick=""` [event](./Event) for the [`BUTTON`](./Button) in order to preform an action when it is pressed.

<br/>

```xml
<FML version="1.0" title="Counter-Page">
     <HEADER>
          <CENTER>
                <TEXT value="FML Demo Home Page"/>
          </CENTER>
     </HEADER>
     <CENTER>
          <COL center="true">
               <TEXT value="You have pushed the button this many times:"/>
               <TEXT id="clicknumber" value="0"/>
          </COL>
     </CENTER>
     <POS bottom="10" right="10">
          <BTN onclick="">
          </BTN>
     </POS>
</FML>
````

<br/>
<br/>

Next, we add the [`ICON`](./Icon) to our [`BUTTON`](./Button) from the [Flutter Icons Library](https://api.flutter.dev/flutter/material/Icons-class.html).

<br/>

```xml
<FML version="1.0" title="Counter-Page">
     <HEADER>
          <CENTER>
                <TEXT value="FML Demo Home Page"/>
          </CENTER>
     </HEADER>
     <CENTER>
          <COL center="true">
               <TEXT value="You have pushed the button this many times:"/>
               <TEXT id="clicknumber" value="0"/>
          </COL>
     </CENTER>
     <POS bottom="10" right="10">
          <BTN onclick="">
               <ICON icon="add">
          </BTN>
     </POS>
</FML>
```

![Added Icon](https://fml.dev/assets/images/docs/first-template-3.png)

<br/>
<br/>

Before we implement our functional component, lets get the sizing correct by adjusting the [`HEADER`](./Header) `height`, the [`TEXT`](./Text) `size` or `style`, and the [`BUTTON`](./Button) `width` and `height`.

<br/>

```xml
<FML version="1.0" title="Counter-Page">
     <HEADER height="46">
          <CENTER>
                <TEXT value="FML Demo Home Page" size="20"/>
          </CENTER>
     </HEADER>
     <CENTER>
          <COL center="true">
               <TEXT value="You have pushed the button this many times:"/>
               <TEXT id="clicknumber" value="0" style="h3"/>
          </COL>
     </CENTER>
     <POS bottom="10" right="10">
          <BTN onclick="" width="40" height="50" radius="50">
               <ICON icon="add"/>
          </BTN>
     </POS>
</FML>
```

![Adjusted Height](https://fml.dev/assets/images/docs/first-template-4.png)

<br/>
<br/>

## Function

Now to create the increments! We will use the `<id>.set()` [event](./Event) to set the value of clicknumber `clicknumber.set`, and in that event we will [evaluate](./Eval) the current value of clicknumber and add 1 using `{clicknumber} + 1`.

<br/>

```xml
<FML version="1.0" title="Counter-Page">
     <HEADER height="46">
          <CENTER>
                <TEXT value="FML Demo Home Page" size="20"/>
          </CENTER>
     </HEADER>
     <CENTER>
          <COL center="true">
               <TEXT value="You have pushed the button this many times:"/>
               <TEXT id="clicknumber" value="0" style="h3"/>
          </COL>
     </CENTER>
     <POS bottom="10" right="10">
          <BTN onclick="clicknumber.set({clicknumber} + 1);" width="40" height="50" radius="50">
               <ICON icon="add"/>
          </BTN>
     </POS>
</FML>
```

![Added Function](https://fml.dev/assets/images/docs/first-template-5.png)

<br/>
<br/>

## Style

And now for some final styling to match the colors. In a full app we would use the [`THEME`](./Theme), but in this case we can simply set attributes, including the [`BUTTON`](./Button) `type` to allow the style to match.

<br/>

```xml
<FML version="1.0" title="Counter-Page">
     <HEADER height="46" color="blue">
          <CENTER>
                <TEXT value="FML Demo Home Page" size="20" color="white"/>
          </CENTER>
     </HEADER>
     <CENTER>
          <COL center="true">
               <TEXT value="You have pushed the button this many times:" color="#7c7c7c"/>
               <TEXT id="clicknumber" value="0" style="h3" color="#7c7c7c"/>
          </COL>
     </CENTER>
     <POS bottom="10" right="10">
          <BTN onclick="clicknumber.set({clicknumber} + 1);" width="40" height="40" radius="50" color="blue" type="elevated">
               <ICON icon="add" color="white"/>
          </BTN>
     </POS>
</FML>
```

![The Final Template](https://fml.dev/assets/images/docs/first-template-6.png)

<br/>
<br/>

There we have it! There is some fine tuning that can be done to get the layout pixel perfect in comparison to the flutter version, yet we see the quick and simple ability to estimate and choose everything on the fly using [FML](https://fml.dev/).

![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/fmlpad/fmlpad.xml?example=fmlpad/examples/counter-app.xml&amp;title=Counter&nbsp;App&nbsp;in&nbsp;FML)

<br/>
<br/>
