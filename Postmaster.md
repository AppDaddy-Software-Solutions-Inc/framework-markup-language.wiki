## Overview

The [`POSTMASTER`](https://github.com/BrayFlex/AppDaddy-Core-Public/wiki/Postmaster) is the manager of the [`POSTBROKER`]'s posting documents. The POSTMASTER can be accessed using the SQL table=POST as well as bound to using the POSTMASTER system bindings. The POSTMASTER has a janitor job that cleans up ALL forms and posts after 7 days, regardless of status. Complete posts are cleaned up after one day.

The postmaster wakes up to attempt posting every 5 minutes, on startup, when the users network status toggles, as well as whenever a new post is placed in the table. The POSTMASTER attempts posting forms that first have NO parents, in no particular order, then attempts forms that have parents in a random order. The POSTMASTER also can register a subform that is dependent on the parents completion. If the parent is save()d, opening a subform() will register that subform with the parent. Upon complete(), the subform will wait on the parents status to be 2 before being allowed to post.

When a document is added to the POSTMASTER, it can be accessed via Android\data\com.clienturl.core\files\POST using the hidden file explorer, and the posting body edited before it is sent out, failed, or pending.

<br/>



#### Table of Contents <!-- omit in toc -->

- [Overview](#overview)
		- [Table Of Contents](#table-of-contents)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Databroker Attributes](#databroker-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
				- [(*fig. b*)](#fig-b)
				- [(*img. b*)](#img-b)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
The [`POSTMASTER`] manages all forms being sent from a mobile device. It wakes up and attempts to post on login and subsequently every 30 minutes.
#### Ideals:
- To view and manage offline/online posting on mobile.

#### Restrictions:
- POSTMASTER is not a widget, but a bindable interface that interacts with the POSTBROKER.
- POSTMASTER does not interact with save(), only complete().
- To bind to non SYSTEM variables, the post table must be called by a DATABROKER.
- To edit a posting body in data, ensure the SQL POST table has its attempts reset to 0 and status to 1 after editing.

<br/>
<br/>


## Bindings (POST TABLE)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| attempts        | Int    | 0       | The the number of attempts the postmaster has made to post a form. |
| maxattempts     | Int    | 101     | The maximum tries the postmaster will make before setting status to 3. |
| key             | String | automatic | The unique key assigned to the posting body. |
| status          | Int    | null   | The status of the document. 1 is incomplete, 2 is complete, 3 is failed/error. |
| url             | String | automatic | The url the postmaster is attempting to post to. |
| date            | String | null   | The initial date posted. |
| method          | String | null   | The method used on the postbroker. |
| info            | String | null  | The returned error if status is 1 or 3. Can be from the server or apk.  |

<br/>
<br/>


<br/>
<br/>
