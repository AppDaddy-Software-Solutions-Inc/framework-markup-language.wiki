## FormField : [ViewableWidget](./ViewableWidget)

The base class from which all widgets that can be used to collect data inside or outside of a form are derrived.

## Attributes
| Name    | Type   | Default | Description                                                                   |
|---------|--------|---------|-------------------------------------------------------------------------------|
| value | string | |  The initial or edited value of the field. |
| default | string |  |   The value if `value` is null or missing.  |
| visible  | bool   | true    |                 | Widget is visible or hidden. Hidden fields that are part of a form are not posted unless the `post` attribute is true   ||
| hint     | string |         |   The hint text displayed within the widget when the value is blank.  ||
| editable | bool   | true |   If the field is editable. Allows for highlighting of text and focus of the field.  ||
| enabled  | bool   | true |   If the field is editable and has styling to denote disabled, as well as blocks focus. ||


## Attributes (if part of a parent `FORM`)
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| post    | bool    | true | Whether or not the widget will post to a postbroker. 'true' will always post even when visible="false", 'false' will never post. |
| mandatory | bool  | false | Pops an alarm if the field is blank when `complete()` is called when in a form. ||
| alarming  | bool   | false |   If the field has an alarm that is being triggered.  ||
| error | bool   | false   |   Set to true to display error border and text.  ||
| errortext | string | '' |   The error text displayed below the widget when `error` is true.  ||

## Events
| Name            | Description |
|-----------------|-------------|
| onchange   | The EVENT string to be executed when the widgets value is changed. | |



### Other Links You May Find Useful:
- [Form](./Form)
- [Event](./Event)
- [Eval](./Eval)
- [Decorated Widget](./DecoratedWidget)