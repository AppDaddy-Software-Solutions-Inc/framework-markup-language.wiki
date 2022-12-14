## Overview

Databinding in FML is the key component to its functional capabilities. Data can be bound to from any source, including [Global Bindings](./Global-Bindings), [Widget](./Widget) attributes, Datasource widgets from both hardware devices such as [`NFC`](./NFC), [Barcode reads and OCR Data](./Camera), HTTP sources such as a [`GET`](./GET) call and more. Databinding is denoted using the {} syntax and the value replacement happens when a [Template](./Template) is first deseriealised before the widgets are rendered, and the value of the binding is manipulated or changed based on its listeners.

Bound data registers listeners to its source, and therefore will always update the state of the binding and any widget that the binding belongs to in response to a change in value, all in real time. For a more broad overview of databinding, check out [Databinding Basics](./Databinding-Basics).



## Widget Attributes and the `this` Keyword

## Eval and Event Syntax

## Global Binding and Declaration

## Datasource Binding
-binding to nested datasources
-binding to nested Data

## Reserved ID's
-data, user, system, stash

## Data and Scoped Widgets

## Passing Bindings
-Passing BINDINGS through urls and binding to them
-Nested Bindings within urls


-Creating DATA
-Troubleshooting bindings