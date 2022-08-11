## Overview  <!-- omit in toc -->
The [`SWITCH`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Switch) is a really simple animated switch button that holds a true/false value.


#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Widget Attributes](#widget-attributes)
- [Example](#example)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
The [`SWITCH`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Switch) displays an on/off(default) state graphical switch.

#### Ideals:
 - Use in scenarios were a user has the option enable/disable something, not for more ambiguous things, sometimes can be used for yes/no questions but often the graphical switch is more natural as a state setting rather than as an answer to a question.  
 - Make sure the `SWITCH` is placed close, ideally to the right of what it controls

#### Restrictions: 
- Do not use a `SWITCH` where by default the value should be null
- `SWITCH` can only have a true/false state


## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| id | String | n/a | id of the switch |✔|
| value | bool | false | defaults to false if not set in template, true shows an on switch, false shows an off switch | |
| enabled | bool | true | enables the switch to be user intractable | |
| visible | bool | true | visibility of the switch | |


## Example
```dart
<BOX layout="row" center="true" expand="false">
	<SWITCH id="sw" />
	<TEXT size="28" value="={sw} ? ':hear_no_evil:' : ':see_no_evil:'" />
</BOX> 
```
Bind to the value directly by the id `sw` or do `sw.value` to determine the `SWITCH`'s current bool value.

![Off](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/switchoff.png) ![On](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/switchon.png)


### Other Widgets You May Find Useful:
- [BUTTON](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Button)
