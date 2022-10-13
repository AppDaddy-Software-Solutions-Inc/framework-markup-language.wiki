## Overview

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Welcome to the [Flutter Markup Language](https://fml.dev/) wiki! Here you can find specific documentation and examples outlining the use of FML. This includes examples of each widget, guidelines and best practices to follow while building your own application with FML. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Flutter Markup Language](https://fml.dev) leverages Google's [Dart](https://dart.dev/) language & UI framework [Flutter](https://flutter.dev/) to parse FML templates into native cross platform code. 

#### FML was designed with 3 provisions for developers
##### 1. **Prototype to Application**
As software developers we know the importance of prototyping but the gap between a non-functional prototype, a functional prototype and a actual application is not optimal. Solutions either sacrificed capability or time, FML is specifically designed to be able to create a non-functional prototype skeleton which can be fleshed into a functional prototype by additional syntax/parameters. The simplicity of the language requires only modifications/tweaks to complete an application. One huge advantage of this is that pieces of the application can be at different prototyping stages depending on the development while still working as a whole application, this optimization offers a lot of flexibility for design, development and testing.

##### 2. **Truly Cross Platform with a Single Codebase**
Write once, run everywhere, an age old ideal but we are confident in our no compromises approach. FML has built in all the platform implementations and UI idiosyncrasies for the developer. This promotes a more uniform application relieving the developer from being an expert on each platform and removing code duplication. Furthermore everything can be modified from looks to functionality if you wish to override the default behavior. 

##### 3. **All the Simplicity Without the Sacrifice of Power**
The syntactic sugar a FML provides for designing user interfaces with the functional power of data binding, logic interpretation and pre-defined events gives developers the best of both worlds. Run into a roadblock with something FML can't do? Let us know and we will make it possible. We don't believe FML should limit any application functionality, our goal is to make it faster and easier to achieve the same functionality as writing in a programming language.


To get started using FML to build applications, visit [fml.dev](https://fml.dev/).

For a functional overview of FML, visit the [About](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/About) page.

For a deeper dive into functionality for developers, visit the [DevDocs](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/DevDocs)!

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  For starting up applications and how-tos, links to [The Basics](#basics), [Widgets](#widgets), [Versions and Changelogs](#versions-and-changelog), and more can be found below.

> NOTE: This documentation is **NOT** compatible with versions older than **FML 1.0.0 beta** released **2022-11-01**.


### Table Of Contents
- [Overview](#overview)
    - [FML was designed with 3 provisions for developers](#fml-was-designed-with-3-provisions-for-developers)
      - [1. **Prototype to Application**](#1-prototype-to-application)
      - [2. **Truly Cross Platform with a Single Codebase**](#2-truly-cross-platform-with-a-single-codebase)
      - [3. **All the Simplicity Without the Sacrifice of Power**](#3-all-the-simplicity-without-the-sacrifice-of-power)
  - [Table Of Contents](#table-of-contents)
- [Basics](#basics)
  - [Setting Up a New Project](#setting-up-a-new-project)
  - [Creating Your Templates](#creating-your-templates)
  - [Deploying Your Project](#deploying-your-project)
- [Widgets](#widgets)
  - [Layout Widgets](#layout-widgets)
  - [User Interaction Widgets](#user-interaction-widgets)
  - [Data UI Widgets](#data-ui-widgets)
  - [Data Storage and Retrieval Widgets](#data-storage-and-retrieval-widgets)
  - [Events and Bindings](#events-and-bindings)
- [User Defined Documents](#user-defined-documents)
- [System Processes](#system-processes)
- [Versions and Changelog](#versions-and-changelog)


<br/> 

***

## Basics
### Setting Up a New Project
* [Setting up a New FML Project]

### Creating Your Templates

* [Widget Structure](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Widget-Structure)
* [Project Structure and Navigation]
* [Layout Basics](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Layout-Basics)
* [Databinding Basics](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databinding-Basics)
* [Creating Your Config]

### Deploying Your Project

* [Root Structure and Pointers]
* [iOS and Android Deployment]
* [Web Deployment]
* [Desktop Application Deployment]
* [Deploying Custom Apps to the App Store]

## Widgets

### Layout Widgets
* [`ANIMATE(nf)`]<!--(https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Animation)--> Animate any widget.
* [`BOX`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Box) The building block for most templates with decorative components.
* [`BUSY(nf)`]<!--(https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Busy)--> Create a custom or use the default busy spinner.
* [`COLUMN/COL`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Column) Lay widgets out vertically.
  - [`EXPAND`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Expanded) Force widgets to share space in a ratio.
* [`FOOTER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Footer) A footer that sits at the bottom of the page.
* [`GRID`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Grid) Layout items in a dynamic grid format from a prototype.
* [`HEADER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Header) A floating or scrolling header that sits at the top of the page.
* [`HTML`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/HTML) Allows for the use of native HTML and CSS elements within the templates.
* [`ICON`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Icon) Insert and control the look of font based flutter icons.
* [`IMAGE/IMG`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Image) Place an image from a URL or local source.
* [`INCLUDE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Include) Insert a separate xml file within the current template using its url.
* [`IFRAME`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Iframe) A widget that allows an iframe to be rendered. 
* [`LIST`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/List) Lay items out in a list view from a protoype. 
* [`MENU`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Menu) A quick menu prototype for rapid UI's.
   - [`ITEM`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Menu-Item)
* [`PAD`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Padding) Add whitespace around and between widgets.
* [`PAGER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Page) Horizontally swipeable pages with event controls. 
* [`ROW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row) Lay children out horizontally.
  - [`EXPAND`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Expanded)
* [`SPLITVIEW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Splitview) Split the screen into two views with an adjustable divider.
  - [`VIEW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/View)
* [`STACK`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Stack) Stack widgets on top of each other and precisely position them on the screen.
  - [`POSITION/POS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Positioned)
* [`SPAN`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Span) Allows multiple TEXT widgets as well as other widgets to be built inline.
* [`TABVIEW`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Tabview) A view that generates tabs to swap between opened templates.
* [`FML`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Template) The outer wrapper of every page.
* [`TEXT/TXT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Text) Format and insert text elements with built in styling.



### User Interaction Widgets
* [`BREADCRUMB`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Breadcrumb) Display a breadcrumb list of visited pages.
* [`BROWSER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Browser) Embed a webpage and navigate within the application.
* [`BUTTON/BTN`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Button) A visually pleasing clickable element.
* [`CAMERA`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/CameraWidget) A template embedded camera that works with mobile or webcams. Can be sized, and used with other widgets.
* [`CHECK`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Checkbox) A checklist form field that returns multiple values.
  - [`OPTION`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Option)
* [`DATETIME`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Datepicker) An input that opens date and/or time pickers.
* [`DRAG(nf)`]<!--(https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Drag-&-Drop) --> Make a widget draggable.
* [`DRAWER(nf)`]<!--(https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Drawer)--> A custom draggable drawer that can be opened from any side of the screen.
* [`DROP(nf)`]<!--(https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Drag-&-Drop) --> Make a widget or area accept draggable widgets.
* [`INPUT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Input) A text input with formatters and error handling.
* [`GESTURE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Link) A non-visual wrapper to make any widget interactable through multiple actions. 
* [`MODAL`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Modal) A resizable and minimizable modal window that can be opened over the existing page.
* [`POPOVER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Popover) A button that opens a context menu over its location.
* [`RADIO`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Radio) A radio button that can only have one option selected.
  - [`OPTION`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Option)
* [`SCRIBBLE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Scribble) A canvas that can be drawn on and saves the drawing.
* [`SCROLL`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Scroller) A widget that creates an endlessly scrollable area.
* [`SELECT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Select) A dropdown menu with multiple options. 
* [`SWITCH`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Switch) A toggle switch that can emit multiple values based on position.
  - [`OPTION`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Option)
* [`SLIDER(nf)`]<!--(https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Slider)--> A sliding value selector within a range.
* [`TIP`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Tooltip) A wrapper that will return a small context menu when hovering or long-pressing a widget. 
* [`TREE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Tree) A collapsible navigation tree with nodes.
  - [`NODE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Node)

### Data UI Widgets
* [`CALENDAR`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Calendar) A google-style calendar widget for scheduling.
* [`CHART`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart) Multiple charts for data visualization.
   - [`CHART AXIS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis)
   - [`CHART SERIES`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Series)
* [`FORM`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Form) A wrapper that automatically handles input fields with built in error handling.
   - [`ALARM`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Alarm) A widget that allows form fields to automatically produce an error state, set text, and preform events upon triggering. This is a more powerful extension of `error`, `errortext`, and `onchange` in a `formfield` widget.
* [`MAP`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Map) A feature packed google map that can display locations.
  - [`PIN`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Location)
* [`TABLE`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Table) A table for data display and editing.
  - [`CELL`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Cell)
  - [`TABLEHEADER/TH`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Datacolumn)
  - [`TABLEROW/TR`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Datarow)


### Data Storage and Retrieval Widgets
* [`DATA`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Data) Return a data set from a widgets xml structure, file, or other data widget.
* [`GET`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Get) A widget for returning data from a network.
* [`POST`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Post) Post data to an API.
* [`SOCKET`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Socket) Open a websocket to send and receive data.
* [`NFC`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/NFC) Read, write and store NFC data.
* [`STREAM`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/STREAM) Access a data stream object and it's associated state and data.
* [`GPS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/GPS) Listen to the device's GPS.
* [`MQTT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/MQTT) Communicate with activeMQ.
* [`BEACON(nf)`]<!--(https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Beacon)--> Communicate with and track distances of bluetooth beacons.
* [`LOCAL`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/SQL) Preform CRUD tasks and create local tables on the device.
* [`BIOMETRIC(nf)`]<!--(https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Biometrics)--> Capture and store facial recognition data. 
* [`CAMERA(nf)`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Camera) Access the native device camera and capture 
images.
  - [`DETECTOR/DETECT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/OCR) Use ML and harvest actionable data from image and video streams such as faces, barcodes, OCR and more.
* [`FILE(nf)`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Camera) Access the native filepicker and store device files.
  - [`DETECTOR/DETECT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/OCR) Use ML and harvest actionable data from image, PDF and video files such as faces, barcodes, OCR and more.
* [`TRANSFORM`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Calc) Do a calculation on data being returned.
  - [`CALC`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Calc) Do a calculation on data being returned.
  - [`FILTER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Filter)  Filter data being returned using eval events.
  - [`PIVOT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Pivot) Pivot data being returned.
  - [`SORT(nf)`]<!--(https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Sort)--> Sort data being returned.



* [`VAR`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Variable) Create variables to store and manipulate data within tempates.
* [`TRIGGER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Trigger) A case statement that can trigger events with or without with breaks. 

### Events and Bindings
* [`Events`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Event) The events that can be called within a template to manipulate widgets and data.
* [`Evaluation`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Eval) The evaluation function and its subclasses.
* [`Global Bindings`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Global-Bindings) The bindables that are available system wide. 


***

## User Defined Documents
* [`THEME`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Theme) The default color themes for widgets in the application.
* [`CONFIG(nf)`]<!--(https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Config)--> The default settings file for the application.
* [`STYLES(nf)`]<!--(https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Styles)--> The default widget attributes and alternate styles for all widgets.

## System Processes
* [`Postmaster`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Postmaster) The posting process for online and offline work.

## Versions and Changelog
For the most recent version, click [`here`](https://fml.dev).
* [`Version 1.0.0 beta - 2022-04-01`]

***
