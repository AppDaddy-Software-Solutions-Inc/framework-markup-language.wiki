## Overview  <!-- omit in toc -->
The [`Calendar`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Calendar) widget element displays a calendar and enables various scheduling / overview modes around date ranges. 


#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
		- [Children:](#children)
- [Widget Attributes](#widget-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*fig. b*)](#fig-b)
				- [(*fig. c*)](#fig-c)
				- [(*img. a*)](#img-a)
				- [(*img. b*)](#img-b)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

## Usage
The [`CALENDAR`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Calendar) outputs a configurable range of time (defaulting to days) which can be used to visually arrange segments or ['BLOCKS']() of time

#### Ideals:
 - Choose a Calendar type and span that best displays the range of information required by the user, or allow them to modify the parameters for custom ranges / views
 - Ensure any data restrictions are reflected in the UI

#### Restrictions: 
> Shared/Group Calendars require auth

> Mobile Drag and Drop requires a "drag-mode" on/off button

> Events that trigger notifications work anytime for mobile/desktop and on the web only if the application is open

#### Children:

## Widget Attributes

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| databroker| String | n/a | |✔|
| mode | String | n/a| WIP |✔|
| layout| String| grid | How to display the calendar data (grid/timeline) |✔|
| color | Color | blue | event/goal/task/reminder color | |
| calendarcolor | Color | white | calendar basecolor |✔|

## Examples
 - Goals:
 - Reminders:
 - Tasks:
 - Events:
 - Countdowns/Remaining:
 - Progress Tracking:

###### (*img. a*)
![Image Example of a complete chart](https://github.com/AppDaddy-Software-Solutions-Inc/CORE-Wiki/blob/main/doc/img/CALENDAR-FIGA.png)

###### (*img. b*)
![Image Example of a complete chart](https://github.com/AppDaddy-Software-Solutions-Inc/CORE-Wiki/blob/main/doc/img/CALENDAR-FIGB.png)


<!--
A brief comment on the code / image displayed, with the figure number above for reference purposes. 
-->


### Other Widgets You May Find Useful:
- [XAXIS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis)
- [YAXIS](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Axis)
- [SERIES](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Chart-Series)
