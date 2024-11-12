## Overview

Events are a string of one or <b>comma</b> ";" separated system or [widget](./Widgets) ***method***'s calls to be executed. Events can contain constants, [bindings](./DataBinding) and [evaluations](./Evaluations) as parameters.   

All [events](./Events) have a return value of ***boolean**. When an ***event*** fails, subsequent events in the list are ignored and execution terminates immediately.

Below is a list of non-widget specific methods. Refer to the individual widget's documetation for a list of ***method**'s su[ported for the specific widget.

## Methods
<table>

<th>Name</th>
<th>Description</th>

<tr>
<td>
alert,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
animate,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
back,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
build,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
clear,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
clearbranding,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
close,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
closeroute,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
complete,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
cont,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
copy,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
focusnode,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
home,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
keypress,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
logon,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
fblogon,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
logoff,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
maximize,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
minimize,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
open,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
openjstemplate,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
openroute,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
post,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
quit,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
refresh,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
replace,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
replaceroute,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
reset,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
saveas,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
save,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
set,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
setbranding,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
showdebug,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
showlog,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
showtemplate,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
sound,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
start,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
stash,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
stop,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
theme,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
toast,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
trigger,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
validate,
(
) 
</td>
<td>
</td>
</tr>

<tr>
<td>
wait
(
$${\color{blue}int}$$ seconds
)
</td>
<td>
Sleeps for the specified nu,ber of seconds before executing the next event in the chain.
</td>
</tr>

</table>


| Name            | Type   | Description | Req Parameters|
|-----------------|--------|-------------|:--------:|
| showlog('format', withHistory)  | string, bool  | exports the error log to a file of the given format as html (default) or csv. withHistory="true" returns all history otherwise just the session log is returned.| |
| showtemplate()  | | exports the current template to a file | |
| showdebug()  | | displays the debug option menu | |
| clearlog()  | | clears the error log | |
| stash(key, value) | string, dynamic | Writes the given `key=value` pair to the persistent cache `HIVE`. This value is bindable and can be retrieved by by the application using syntax binding, {STASH.<key>}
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
- [Scope](./Scope)
- [Data Binding](./DataBinding)
- [Evaluations](./Evaluations)
- [Widgets](./Widget)

