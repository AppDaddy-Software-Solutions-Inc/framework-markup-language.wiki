## Overview

The [`EVENT`](./Event)s are positional arguments that can be chained together (using ;) and bound to data or widgets. [`EVENT`](./Event)s are used in trigger parameters such as onclick and oncomplete, as well as being called within `[Evaluation](./Eval)` statements. When an event acts on a widget, the event is called using id.event(parameters); if it manipulates a widget, id.attribute.event(parameters); if it acts on an attrubute directly (such as set), or simply event(parameters); if it acts within the framework as a whole.

Events, like databinding, can interact with their own caller or it's parent (parent as of 2.0.0) using the this.event() caller, and parent.event() caller opposed to using the set ID's.

Events automatically evaluate non string parameters, so an eval can be passed directly to an event if not wrapped in 'single quotes' such as id.visible.set(!{id.visible}).

#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Event Types](#event-types)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
To manipulate custom behavior and data dynamically within the system.

#### Ideals:
- Chained to preform complex UI interactions.
- Within an evaluation statement.
- To bind and manipulate data.
- To navigate through custom buttons.

#### Restrictions:
- Events need to be placed within a widgets attribute and will not fire as a standalone. 
- Events are broadcast in order, but do not await their completion before moving to the next event. 

## Event Types
| Name            | Type   | Description | Req Parameters|
|-----------------|--------|-------------|:--------:|
| &lt;id>.attribute.set(value)  | dynamic  | Sets the value of a widgets attribute, if no attribute is given it sets the value attribute. | all |
| &lt;id>.save(complete)  | bool   | saves the form locally or to the api if possible. If no id is given, it will save the first form found walking up the widget tree.| 'id' |
| &lt;id>.complete()  | string   | completes a form, table, list or grid.  If no id is given, it will complete() the first widget found walking up the widget tree. | n/a |
| export('format', raw)  | string, bool   | exports table to a format, includes 'csv'. Whether or not to export as raw in a table.  | 'format' |
| showlog('format', withHistory)  | string, bool  | exports the error log to a file of the given format as html (default) or csv. withHistory="true" returns all history otherwise just the session log is returned.| |
| showtemplate()  | | exports the current template to a file | |
| showdebug()  | | displays the debug option menu | |
| clearlog()  | | clears the error log | |
| stash(key, value) | string, dynamic | Writes the given `key=value` pair to the persistent cache `HIVE`. This value is bindable and can be retrieved by by the application using syntax binding, {STASH.<key>}
| scroll('Direction', Pixels)  | string, Int   | Scrolls a given amount in the given direction 'up', 'down', 'left', 'right'. | all |
| back()  | string   |  pops the current page off the navigation stack  | n/a |
| refresh()  | string   | refreshes the current page, for data refresh use `id.start()` | n/a |
| &lt;id&gt;.start(refresh)  | bool   | Querys a `DATA` type widget, if refresh is true it forces all values to be re-queried. | 'data ID' |
| &lt;id&gt;.stop()  | string   | Stops the process of a `DATA` type widget (SOCKET/NFC/CAMERA) | 'id' |
| wait(seconds)  | string   | waits x seconds before performing the next action in sequence | 'seconds' |
| alert(type, 'title', 'message', 'phrase1', 'phrase2')  | strings   | pops an alert dialog, types are 'error','info','modal','success','warning','none' | 'type' |
| toast('message', duration)  | string, int   | Toasts a message from the bottom of the screen with a duration in seconds (3 by default). | 'type' |
| continue(type, 'title', 'message', 'phrase1', 'phrase2')  | strings  | pops an alert dialog with y/n options that exits the event chain if 'no' is selected | 'type' |
| open('url', 'modal', 'transition')  | string, bool, string   | opens a url as a new window or modal, with transitions if added | 'url' |
| replaceroute('url', 'transition')  | string, string  | replaces the existing window with a new window with transitions if added | 'url' |
| &lt;id>.close()  | string   | closes the window with the correstponding ID. If no id is given, it will close the first closeable widget walking up the tree. | 'windowID' |
| page('pageID/Number/Command')  | string   | Opens a page in the [`PAGE`] widget, and navigates to the specified page. Can also use 'previous', 'next', 'first', and 'last' | 'pageID/Number/Command' |
| sound('file', 'url', 'duration(s)')  | string, string, int   | plays a sound when triggered | all |
| &lt;id>.clear()  | string   |  Clears the data from a DATA type widget.  | . |
| &lt;id>.trigger()  || Triggers the 'TRIGGER' widget.  | . |
| &lt;id>.animate(enabled)  | bool  | Animates the widget. | all |
| &lt;id>.copy()  | bool  | Copies the value of the widget to clipboard. | all |
| signInWithFirebase('provider','refresh')  | string, bool  | Launches a firebase login using the specified openID provider (facebook, microsoft, google). On success, the Json Web Token (Jwt) is copied to the SYSTEM.jwt bindable and placed in subsequent Authorization Headers on Http Calls. All claims in the jwt are bindable as USER.<claim>. Refresh (default=true) refreshes the current page on success. This requires firebase setup in order to work | all |
| signInWithJwt('token','validateAge','validateSignature' 'refresh')  | string, bool, bool, bool  | Validates the Json Web Token (jwt) (if specified). The Json Web Token (Jwt) is then copied to the SYSTEM.jwt bindable and placed in subsequent Authorization Headers on Http Calls. All claims in the jwt are bindable as USER.<claim>. Refresh (default=true) refreshes the current page on success. | all |



## Examples

[See All Event Examples Here](https://fml.dev/#/assets/templates/examples/examples.xml)

###### (*fig. a*)
A sequence of [`EVENTS`] that set a [`VAR`] and close the page when confirmed.  
```xml
<FML id="temp1">
	<VAR id="test" value="3">
	<BUTTON onclick="test.set(4);continue('error', 'Continue?', 'Did you want to test?');temp1.close('');'">
</FML>
```
 

## Other Widgets You May Find Useful:
- [Datasources](./Datasources)

