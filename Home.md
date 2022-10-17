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

For a functional overview of FML, visit the [About](./About) page.

For a deeper dive into functionality for developers, visit the [DevDocs](./DevDocs)!

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  For starting up applications and how-tos, links to [The Basics](#basics), [Widgets](#widgets), [Versions and Changelogs](#versions-and-changelog), and more can be found below.

> NOTE: This documentation is **NOT** compatible with versions older than **FML 1.0.0 beta** released **2022-11-01**.


### Table of Contents <!-- omit in toc -->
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

* [Widget Structure](./Widget-Structure)
* [Project Structure and Navigation]
* [Layout Basics](./Layout-Basics)
* [Databinding Basics](./Databinding-Basics)
* [Creating Your Config]

### Deploying Your Project

* [Root Structure and Pointers]
* [iOS and Android Deployment]
* [Web Deployment]
* [Desktop Application Deployment]
* [Deploying Custom Apps to the App Store]

## Widgets

### Layout Widgets
* [`ANIMATE(nf)`]<!--(./Animation)--> Animate any widget.
* [`BOX`](./Box) The building block for most templates with decorative components.
* [`BUSY(nf)`]<!--(./Busy)--> Create a custom or use the default busy spinner.
* [`COLUMN/COL`](./Column) Lay widgets out vertically.
  - [`EXPAND`](./Expanded) Force widgets to share space in a ratio.
* [`FOOTER`](./Footer) A footer that sits at the bottom of the page.
* [`GRID`](./Grid) Layout items in a dynamic grid format from a prototype.
* [`HEADER`](./Header) A floating or scrolling header that sits at the top of the page.
* [`HTML`](./HTML) Allows for the use of native HTML and CSS elements within the templates.
* [`ICON`](./Icon) Insert and control the look of font based flutter icons.
* [`IMAGE/IMG`](./Image) Place an image from a URL or local source.
* [`INCLUDE`](./Include) Insert a separate xml file within the current template using its url.
* [`IFRAME`](./Iframe) A widget that allows an iframe to be rendered. 
* [`LIST`](./List) Lay items out in a list view from a protoype. 
* [`MENU`](./Menu) A quick menu prototype for rapid UI's.
   - [`ITEM`](./Menu-Item)
* [`PAD`](./Padding) Add whitespace around and between widgets.
* [`PAGER`](./Page) Horizontally swipeable pages with event controls. 
* [`ROW`](./Row) Lay children out horizontally.
  - [`EXPAND`](./Expanded)
* [`SPLITVIEW`](./Splitview) Split the screen into two views with an adjustable divider.
  - [`VIEW`](./View)
* [`STACK`](./Stack) Stack widgets on top of each other and precisely position them on the screen.
  - [`POSITION/POS`](./Positioned)
* [`SPAN`](./Span) Allows multiple TEXT widgets as well as other widgets to be built inline.
* [`TABVIEW`](./Tabview) A view that generates tabs to swap between opened templates.
* [`FML`](./Template) The outer wrapper of every page.
* [`TEXT/TXT`](./Text) Format and insert text elements with built in styling.



### User Interaction Widgets
* [`BREADCRUMB`](./Breadcrumb) Display a breadcrumb list of visited pages.
* [`BROWSER`](./Browser) Embed a webpage and navigate within the application.
* [`BUTTON/BTN`](./Button) A visually pleasing clickable element.
* [`CAMERA`](./CameraWidget) A template embedded camera that works with mobile or webcams. Can be sized, and used with other widgets.
* [`CHECK`](./Checkbox) A checklist form field that returns multiple values.
  - [`OPTION`](./Option)
* [`DATETIME`](./Datepicker) An input that opens date and/or time pickers.
* [`DRAG(nf)`]<!--(./Drag-&-Drop) --> Make a widget draggable.
* [`DRAWER(nf)`]<!--(./Drawer)--> A custom draggable drawer that can be opened from any side of the screen.
* [`DROP(nf)`]<!--(./Drag-&-Drop) --> Make a widget or area accept draggable widgets.
* [`INPUT`](./Input) A text input with formatters and error handling.
* [`GESTURE`](./Link) A non-visual wrapper to make any widget interactable through multiple actions. 
* [`MODAL`](./Modal) A resizable and minimizable modal window that can be opened over the existing page.
* [`POPOVER`](./Popover) A button that opens a context menu over its location.
* [`RADIO`](./Radio) A radio button that can only have one option selected.
  - [`OPTION`](./Option)
* [`SCRIBBLE`](./Scribble) A canvas that can be drawn on and saves the drawing.
* [`SCROLL`](./Scroller) A widget that creates an endlessly scrollable area.
* [`SELECT`](./Select) A dropdown menu with multiple options. 
* [`SWITCH`](./Switch) A toggle switch that can emit multiple values based on position.
  - [`OPTION`](./Option)
* [`SLIDER(nf)`]<!--(./Slider)--> A sliding value selector within a range.
* [`TIP`](./Tooltip) A wrapper that will return a small context menu when hovering or long-pressing a widget. 
* [`TREE`](./Tree) A collapsible navigation tree with nodes.
  - [`NODE`](./Node)

### Data UI Widgets
* [`CALENDAR`](./Calendar) A google-style calendar widget for scheduling.
* [`CHART`](./Chart) Multiple charts for data visualization.
   - [`CHART AXIS`](./Chart-Axis)
   - [`CHART SERIES`](./Chart-Series)
* [`FORM`](./Form) A wrapper that automatically handles input fields with built in error handling.
   - [`ALARM`](./Alarm) A widget that allows form fields to automatically produce an error state, set text, and preform events upon triggering. This is a more powerful extension of `error`, `errortext`, and `onchange` in a `formfield` widget.
* [`MAP`](./Map) A feature packed google map that can display locations.
  - [`PIN`](./Location)
* [`TABLE`](./Table) A table for data display and editing.
  - [`CELL`](./Cell)
  - [`TABLEHEADER/TH`](./Datacolumn)
  - [`TABLEROW/TR`](./Datarow)


### Data Storage and Retrieval Widgets
* [`DATA`](./Data) Return a data set from a widgets xml structure, file, or other data widget.
* [`GET`](./Get) A widget for returning data from a network.
* [`POST`](./Post) Post data to an API.
* [`SOCKET`](./Socket) Open a websocket to send and receive data.
* [`NFC`](./NFC) Read, write and store NFC data.
* [`STREAM`](./STREAM) Access a data stream object and it's associated state and data.
* [`GPS`](./GPS) Listen to the device's GPS.
* [`MQTT`](./MQTT) Communicate with activeMQ.
* [`BEACON(nf)`]<!--(./Beacon)--> Communicate with and track distances of bluetooth beacons.
* [`LOCAL`](./SQL) Preform CRUD tasks and create local tables on the device.
* [`BIOMETRIC(nf)`]<!--(./Biometrics)--> Capture and store facial recognition data. 
* [`CAMERA(nf)`](./Camera) Access the native device camera and capture 
images.
  - [`DETECTOR/DETECT`](./OCR) Use ML and harvest actionable data from image and video streams such as faces, barcodes, OCR and more.
* [`FILE(nf)`](./Camera) Access the native filepicker and store device files.
  - [`DETECTOR/DETECT`](./OCR) Use ML and harvest actionable data from image, PDF and video files such as faces, barcodes, OCR and more.
* [`TRANSFORM`](./Calc) Do a calculation on data being returned.
  - [`CALC`](./Calc) Do a calculation on data being returned.
  - [`FILTER`](./Filter)  Filter data being returned using eval events.
  - [`PIVOT`](./Pivot) Pivot data being returned.
  - [`SORT(nf)`]<!--(./Sort)--> Sort data being returned.



* [`VAR`](./Variable) Create variables to store and manipulate data within tempates.
* [`TRIGGER`](./Trigger) A case statement that can trigger events with or without with breaks. 

### Events and Bindings
* [`Events`](./Event) The events that can be called within a template to manipulate widgets and data.
* [`Evaluation`](./Eval) The evaluation function and its subclasses.
* [`Global Bindings`](./Global-Bindings) The bindables that are available system wide. 


***

## User Defined Documents
* [`THEME`](./Theme) The default color themes for widgets in the application.
* [`CONFIG(nf)`]<!--(./Config)--> The default settings file for the application.
* [`STYLES(nf)`]<!--(./Styles)--> The default widget attributes and alternate styles for all widgets.

## System Processes
* [`Postmaster`](./Postmaster) The posting process for online and offline work.

## Versions and Changelog
For the most recent version, click [`here`](https://fml.dev).
* [`Version 1.0.0 beta - 2022-04-01`]

***
