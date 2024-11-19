Events are a list of one or more <b>comma</b> ";" separated system or [widget](./Widgets) ***method***'s calls to be executed. Events can contain constants, [bindings](./DataBinding) and [evaluations](./Evaluations) as parameters.   

All [events](./Events) have a return value of ***boolean**. When an ***event*** fails, subsequent events in the list are ignored and execution terminates immediately.

Below is a list of non-widget specific methods. Refer to widget documentation for supported ***method***'s.

## Methods
<table>

<th>Name</th>
<th>Description</th>

<tr>
<td>
alert
(
[
$${\color{blue}string}$$ type = "none",
$${\color{blue}string}$$ title,
$${\color{blue}string}$$ message
]
) 
</td>
<td>
Pops an alert dialog with the specified <b><i>title</b></i> and <b><i>message</b></i> displayed and the icon defined by <b><i>type</b></i> as 
<li>error</li> 
<li>success</li>
<li>info</li>
<li>modal</li>
<li>warning</li>
<li>none</li>
<br>
<img src="https://pad.fml.dev/images/wiki-show-example.png" height="12">&nbsp;&nbsp;<a href="https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/event/alert-example1.xml">See it in Action</a>
</td>
</tr>

<tr>
<td>
back
(
$${\color{blue}dynamic}$$ until = 1
) 
</td>
<td>
This is a convenience method for <b><i>close()</b></i> an is intended for the sole purpose of readability. Refer to the <b><i>close()</b></i> method below.
<br>
<img src="https://pad.fml.dev/images/wiki-show-example.png" height="12">&nbsp;&nbsp;<a href="https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/event/back-example1.xml">See it in Action</a>
</td>
</tr>

<tr>
<td>
build
(
$${\color{blue}string}$$ xml,
[
$${\color{blue}bool}$$ modal = false,
$${\color{blue}string}$$ transition
]
) 
</td>
<td>
Builds and parses a new template from the supplied <b><i>xml</b></i> string. 

If <b><i>modal</b></i> is <b><i>true</b></i>, the template is opened in a modal window on the same page.

If <b><i>modal</b></i> is <b><i>false</b></i>, the template is opened in a new page pushed onto the naviagtion stack. 

The <b><i>transition</b></i> between pages can be
</td>
</tr>

<tr>
<td>
clearbranding
(
) 
</td>
<td>
Application <b><i>branding</b></i> is a build in feature in FML mobile for setting a custom icon and title for an application whene the application is launched for the first time. 
<br><br>
Once the application has been <b><i>branded</b></i>, the only way to clear the brading is via this method. 
<br><br>
This method is rarely used an is more for development purposes. 
</td>
</tr>

<tr>
<td>
close
(
$${\color{blue}dynamic}$$ until = 1
) 
</td>
<td>
Close pops pages off the navigation stack.  

If <b><i>until </i></b> is an <i>integer</i>, <b><i>back</i></b> will pop the specified number of pages or until the root page is encountered. 

If <b><i>until </i></b> is non-numeric <i>string</i>, <b><i>until</i></b> is assumed to be the name of the page. If a page by that name is on the navigation stack, pages ahead of the page are removed from the navigation stack. 

For example:
<li>close()  - Pops the current page</li>
<li>close(5) - Pops 5 pages off the navigation stack</li>
<li>close('main.xml') - Pops pages until page <b><i>main.xml</b></i> </li>
</tr>


<tr>
<td>
continue
(
[
$${\color{blue}string}$$ type = "none",
$${\color{blue}string}$$ title,
$${\color{blue}string}$$ message,
$${\color{blue}string}$$ phrase1 = 'Yes',
$${\color{blue}string}$$ phrase2 = 'No',
]
) 
</td>
<td>
Pops a dialog box with the specified <b><i>title</b></i> and <b><i>message</b></i> displayed and the icon defined by <b><i>type</b></i> as 
<li>error</li> 
<li>success</li>
<li>info</li>
<li>modal</li>
<li>warning</li>
<li>none</li>

In addition, the dialog includes 2 buttons, <b><i>left</b></i> and <b><i>right</b></i>. The <b><i>left</b></i> button when clicked returns <b><i>true</b></i>, the <b><i>right</b></i> button returns <b><i>false</b></i>. If <b><i>false</b></i>, the method returns <b><i>false</b></i> and execution of subsequent methods terminates immediately. This is used quite often when confirming before submission of forms or when exiting a page. 
<br>
<img src="https://pad.fml.dev/images/wiki-show-example.png" height="12">&nbsp;&nbsp;<a href="https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/event/continue-example1.xml">See it in Action</a></td>
</tr>

<tr>
<td>
copy
(
$${\color{blue}string}$$ text,
[
$${\color{blue}string}$$ toast = true,
]
) 
</td>
<td>
Copies the specified <b><i>text</b></i> to the clipboard. If <b><i>toast</b></i> is true, a system toast message "<i>Copied to Clipboard ...</i>" is displayed.
<br>
<img src="https://pad.fml.dev/images/wiki-show-example.png" height="12">&nbsp;&nbsp;<a href="https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/event/copy-example1.xml">See it in Action</a></td>
</td>
</tr>


<tr>
<td>
logon
(
$${\color{blue}string}$$ provider,
[
$${\color{blue}bool}$$ refreshPage = true
]
) 
</td>
<td>
Negotiates a third party signin using <a href="https://firebase.google.com/docs/auth">Firebase</a> authentication where 
<b><i>provider</b></i> is <b><i>microsoft</b></i>, <b><i>facebook</b></i>, <b><i>google</b></i>, etc.
<br><br>
Before use, Firebase must be configured as per these <a href="https://firebase.google.com/docs/auth/where-to-start">setup</a> instructions. 
<br><br>
Additionally, the provided <b><i>FIREBASE_API_KEY</b></i> and <b><i>FIREBASE_AUTH_DOMAIN</b></i> entries must be added to the <a href="https://github.com/AppDaddy-Software-Solutions-Inc/framework-markup-language/wiki/Config">config.xml</a> file.
<br><br>
Default oauth provider scopes are <b><i>['email', 'profile']</b></i>.
<br><br>
On valid login, subsequent <a href="https://github.com/AppDaddy-Software-Solutions-Inc/framework-markup-language/wiki/Http">HTTP</a> requests will include the providers <a href="https://jwt.io">json web token</a> in the <b><i>request authorization header</b></i>. 
<br><br>
Sets <b><i>{USER.connected}</b></i> to <b><i>true</b></i> and sets a <b><i>{USER.&lt;claim>}</b></i> bindable for each public claim in the <a href="https://jwt.io">jwt</a>.
<br><br>
It is a good practice for the remote server to validate this <a href="https://jwt.io">jwt</a> with the provider and return a local <a href="https://jwt.io">jwt</a> in the <b><i>response authorization header</b></i> as described <a href="https://github.com/AppDaddy-Software-Solutions-Inc/framework-markup-language/wiki/Authentication">here</a>.
<br><br>
If <b><i>refreshPage</b></i> is set, the current page is refreshed after successful logon.
<br><br>
This is somewhat tricky to setup for mobile on Android as it requires a custom compile. We can help. Book a meeting with us and lets discuss it.
<br><br>
<img src="https://pad.fml.dev/images/wiki-show-example.png" height="12">&nbsp;&nbsp;<a href="https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/logon-example1.xml">See it in Action</a>
</td>
</tr>

<tr>
<td>
logoff
(
[
$${\color{blue}bool}$$ refreshPage = true
]
) 
</td>
<td>
Logs the current user out and signs out of third party signin. Sets <b><i>{USER.connected}</b></i> to <b><i>false</b></i> and clears all <b><i>{USER.&lt;claim>}</b></i> bindables.
<br><br>
If <b><i>refreshPage</b></i> is set, the current page is refreshed after successful logon.
<br><br>
<img src="https://pad.fml.dev/images/wiki-show-example.png" height="12">&nbsp;&nbsp;<a href="https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/logon-example1.xml">See it in Action</a>
</td>
</tr>

<tr>
<td>
open
(
$${\color{blue}string}$$ url,
[
$${\color{blue}bool}$$ modal = false,
$${\color{blue}string}$$ transition = "platform",
$${\color{blue}bool}$$ replace = false,
$${\color{blue}bool}$$ replaceAll = false
]
) 
</td>
<td>
Opens the a window and loads the specified <b><i>url</b></i> where <b><i>url</b></i> is a valid web address <i>(ie. http://google.com)</i>, a full or partial path to an fml <b><i>template</b></i>  <i>(ie. /templates/main.xml)</i>
<br><br>
If <b><i>modal</b></i> is set, the page is displayed in a popup window.
<br><br>
The <b><i>transition</b></i> defines how the page animates into view.
<li>none</li> 
<li>platform</li>
<li>fade</li>
<li>slideleft</li>
<li>slideright</li>
<li>zoom</li>
<li>rotate</li>
<br>
If <b><i>replace</b></i> is set, the current page is replaced by the new page.
<br><br>
If <b><i>replaceAll</b></i> is set, all pages are removed and the new page is displayed.
</td>
</tr>

<tr>
<td>
refresh
(
) 
</td>
<td>
Reloads the current page's template from the server and reloads the current page.
</td>
</tr>

<tr>
<td>
saveas
(
$${\color{blue} dynamic}$$ content,
[
$${\color{blue} string}$$ fileName = "file.txt"
]
) 
</td>
<td>
Encodes <b><i>content</b></i> as UTF8 and launches the platform's file save dialog.
</td>
</tr>

<tr>
<td>
set
(
$${\color{blue} string}$$ key,
$${\color{blue} int}$$ value
) 
</td>
<td>
Alternate method for setting a <a href="./DataBinding">bindable</a>
<br><br>
Sets the widget property identified by <b><i>id</b></i> to the specified <b><i>value</b></i>.
<br><br>
Example: <i>set('myicon.color','red')</i> 
</td>
</tr>


<tr>
<td>
sound
(
[
$${\color{blue} string}$$ url = "beep",
$${\color{blue} int}$$ duration = 0
]
) 
</td>
<td>
Plays the specified .wav or .mps sound file located at <b><i>url</b></i> for <b><i>duration</b></i> seconds or until finished, whichever is less. 
<br><br>
If <b><i>url</b></i> is not specified, a default <b><i>beep</b></i> sound is played. 
<br><br>
If <b><i>duration</b></i> &lt;=0, the sounds plays once to completion. 
<br><br>
<img src="https://pad.fml.dev/images/wiki-show-example.png" height="12">&nbsp;&nbsp;<a href="https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/event/sound-example1.xml">See it in Action</a></td>
</td>
</tr>

<tr>
<td>
stash
(
$${\color{blue} string}$$ key,
$${\color{blue} int}$$ value
) 
</td>
<td>
Alternate method for setting a <a href="./Stash">STASH</a> value.
<br><br>
Sets the stash <b><i>key</b></i> to the specified <b><i>value</b></i>.
<br><br>
Example: <i>stash('first_name','joe')</i> 
</td>
</tr>

<tr>
<td>
theme
(
$${\color{blue}string}$$ brightness,
[
$${\color{blue}string}$$ colorScheme,
$${\color{blue}string}$$ font = "Roboto"
]
) 
</td>
<td>
Set the current <b><i>theme</b></i> to the specified <b><i>brightness (light, dark)</b></i> and <a href="./Colors">color<a> scheme using the specified google <a href="https://fonts.google.com">font<a>.
<br><br>
<img src="https://pad.fml.dev/images/wiki-show-example.png" height="12">&nbsp;&nbsp;<a href="https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/event/theme-example1.xml">See it in Action</a></td>
</td>
</tr>

<tr>
<td>
toast 
(
$${\color{blue} string}$$ message,
[
$${\color{blue} int}$$ duration = 2
]
</td>
<td>
Displays the specified <b><i>message</b></i> as a system toast for <b><i>duration</b></i> seconds.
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
Sleeps for the specified number of seconds before executing the next event in the chain.
</td>
</tr>

</table>
 
## Other Widgets You May Find Useful:
- [Scope](./Scope)
- [Data Binding](./DataBinding)
- [Evaluations](./Evaluations)
- [Widgets](./Widget)

