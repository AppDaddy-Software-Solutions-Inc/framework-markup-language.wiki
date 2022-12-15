## Overview


## Events
| Name     | Type   | Req | Default | Description                                                                                                           |
|----------|--------|:---:|---------|----------------------------------------------------------------------------------------------------------------------|
| open('url', 'modal', 'transition')  | string, bool, string   | opens a url as a new window or modal, with transitions if added | 'url' |
| replace('url', 'transition')  | string, string  | replaces the existing window with a new window with transitions if added | 'url' |
| &lt;id>.close()  | string   | closes the window with the correstponding ID. If no id is given, it will close the first closeable widget walking up the tree. | 'windowID' |
| page('pageID/Number/Command')  | string   | Opens a page in the [`PAGE`] widget, and navigates to the specified page. Can also use 'previous', 'next', 'first', and 'last' | 'pageID/Number/Command' |

## The Navigation Stack


## Best Practices


Passing through via urls for vars and data, etc