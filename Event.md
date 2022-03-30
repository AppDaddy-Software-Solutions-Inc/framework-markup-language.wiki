## Overview

The [`EVENTS`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) are positional arguments that can be chained together and bound to data or widgets. [`EVENTS`]() are used in trigger parameters such as onclick and oncomplete, as well as being chanined with `eval()` statements. When an event acts on a widget, the event is called using id.event(parameters).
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
- Chained to a trigger attribute.
- Within an eval statement.
- To bind data.
- To navigate through custom buttons.

#### Restrictions:
- Events need to be placed within a widgets attribute and will not fire as a standalone. 


<br/>
<br/>


## Event Types
| Name            | Type   | Description | Req Parameters|
|-----------------|--------|-------------|:--------:|
| id.set(value, attribute)  | dynamic, attribute  | Sets the value of a widgets attribute, if blank it sets value=. | all |
| save(id, complete)  | String, bool   | saves locally or to the api if possible. | 'id' |
| complete(id)  | String   | completes a form, table, list or grid. | n/a |
| export('format', raw)  | String, bool   | exports table to a format, includes 'csv'. Whether or not to export as raw in a table.  | 'format' |
| scroll('Direction', Pixels)  | String, Int   | Scrolls a given amount in the given direction 'up', 'down', 'left', 'right'. | all |
| back()  | String   |  pops the current page off the navigation stack  | n/a |
| refresh()  | String   | refreshes the current page, for data refresh use `fire('id')` | n/a |
| id.start(Refresh)  | String, bool   | Querys a `DATA` widget, if refresh is true it forces all values to be re-queried. | 'data ID' |
| id.stop()  | String   | send posting data from the `DATA` widget | 'postbrokerID' |
| wait(seconds)  | String   | waits x seconds before performing the next action in sequence | 'seconds' |
| alert(type, 'title', 'message', 'phrase1', 'phrase2')  | Strings   | pops an alert dialog, types are 'error','info','modal','success','warning','none' | 'type' |
| continue(type, 'title', 'message', 'phrase1', 'phrase2')  | Strings  | pops an alert dialog with y/n options that exits the event chain if 'no' is selected | 'type' |
| open('url', 'modal', 'transition')  | String, bool, string   | opens a url as a new window or modal, with transitions if added | 'url' |
| close('windowID')  | String   | closes the window with the correstponding ID | 'windowID' |
| page('pageID/Number/Command')  | String   | Opens a page in the [`PAGE`] widget, and navigates to the specified page. Can also use 'previous', 'next', 'first', and 'last' | 'pageID/Number/Command' |
| sound('file', 'url', 'duration(s)')  | String, string, int   | plays a sound when triggered | all |
|||||
|(F) keypress('key', 'action')  | String   | null   | . |
|(F) barcode('id', 'value')  | String   | null   | . |
|(F) faces('id', 'value')  | String   | null   | . |
|(F) ocr('id', 'value')  | String   | null   | . |
|(F) delete('id')  | String   |    | . |
|(F) quit('id', 'value')  | String |   null   | . |
|(F) sort('id', 'value')  | String   |  | . |
|(F) zoom('zoom')  | String   | zooms a certain amount around the coordinate given | all |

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