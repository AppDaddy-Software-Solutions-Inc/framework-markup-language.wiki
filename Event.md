## Overview

The [`EVENTS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) are positional arguments that can be chained together and bound to data or widgets. [`EVENTS`]() are used in trigger parameters such as onclick and oncomplete, as well as being called within `[Evaluation]()` statements. When an event acts on a widget, the event is called using id.event(parameters) if it manipulates a widget, or event(parameters) if it acts within the framework as a whole.
<br/>



#### Table Of Contents

- [Overview](#overview)
		- [Table Of Contents](#table-of-contents)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Event Types](#eventtypes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*fig. b*)](#fig-b)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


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


<br/>
<br/>


## Event Types
| Name            | Type   | Description | Req Parameters|
|-----------------|--------|-------------|:--------:|
| id.set(value, attribute)  | dynamic, attribute  | Sets the value of a widgets attribute, if blank it sets value=. | all |
| id.save(complete)  | bool   | saves the form locally or to the api if possible. If no id is given, it will save the first form found walking up the widget tree.| 'id' |
| id.complete()  | String   | completes a form, table, list or grid.  If no id is given, it will complete() the first widget found walking up the widget tree. | n/a |
| export('format', raw)  | String, bool   | exports table to a format, includes 'csv'. Whether or not to export as raw in a table.  | 'format' |
| scroll('Direction', Pixels)  | String, Int   | Scrolls a given amount in the given direction 'up', 'down', 'left', 'right'. | all |
| back()  | String   |  pops the current page off the navigation stack  | n/a |
| refresh()  | String   | refreshes the current page, for data refresh use `id.start()` | n/a |
| id.start(Refresh)  | bool   | Querys a `DATA` type widget, if refresh is true it forces all values to be re-queried. | 'data ID' |
| id.stop()  | String   | Stops the process of a `DATA` type widget | 'id' |
| wait(seconds)  | String   | waits x seconds before performing the next action in sequence | 'seconds' |
| alert(type, 'title', 'message', 'phrase1', 'phrase2')  | Strings   | pops an alert dialog, types are 'error','info','modal','success','warning','none' | 'type' |
| toast('message', duration)  | String, int   | Toasts a message from the bottom of the screen with a duration in seconds (3 by default). | 'type' |
| continue(type, 'title', 'message', 'phrase1', 'phrase2')  | Strings  | pops an alert dialog with y/n options that exits the event chain if 'no' is selected | 'type' |
| open('url', 'modal', 'transition')  | String, bool, string   | opens a url as a new window or modal, with transitions if added | 'url' |
| id.close()  | String   | closes the window with the correstponding ID. If no id is given, it will close the first closeable widget walking up the tree. | 'windowID' |
| page('pageID/Number/Command')  | String   | Opens a page in the [`PAGE`] widget, and navigates to the specified page. Can also use 'previous', 'next', 'first', and 'last' | 'pageID/Number/Command' |
| sound('file', 'url', 'duration(s)')  | String, string, int   | plays a sound when triggered | all |
| id.clear()  | String   |  Clears the data from a DATA type widget.  | . |
| id.trigger()  || Triggers the 'TRIGGER' widget.  | . |
| id.animate(enabled)  | bool  | Animates the widget. | all |
| id.copy()  | bool  | Copies the value of the widget to clipboard. | all |
|||||
|(F) quit('id', 'value')  | String |   null   | . |
|(F) zoom('zoom')  | String   | zooms a certain amount around the coordinate given | all |
|(F) id.scroll()  | String   | scrolls to a certain widget if within the scroll widget. | all |
|(F) id.toggle('attribute')  | String   | Toggles the boolean value of the given attribute. | all |

<br/>
<br/>


## Examples
<br/>

```xml
<TEMPLATE id="temp1">
<VAR id="test" value="3">
<BUTTON onclick="set('test', '4'); continue('error', 'Continue?', 'Did you want to test?');(close('temp1'))">
</TEMPLATE>

```
###### (*fig. a*)
A sequence of [`EVENTS`] that set a [`VAR`] and close the page when confirmed.   

<br/>
<br/>
<br/>



### Other Widgets You May Find Useful:
- [Locations Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget)
- [Databroker Widget]()
- [Framework Widgets](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Framework-Wrapped-Widgets)
<br/>
<br/>
<br/>