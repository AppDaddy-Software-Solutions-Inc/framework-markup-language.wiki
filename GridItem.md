## Methods
| Name            | Description |
|-----------------|-------------|
| select(index)   | Selects the list item at the specified `index` |
| deselect(index)   | Deselects the list item at the specified `index` |
| clear() | deselects any/all selected items |
| insert(data, index) | Inserts a new item at the specified `index`. If `index` is not specified, the item is inserted in the first position. New items are created as a copy of the first item in the table using the supplied `data`. The `data` parameter can be either json or xml and is automatically added to the `datasource`. |
| delete(index)       | Deletes the item at the specified `index`, fires the `ondelete` handler of the item (if specified) and removes the corresponding item from the `datasource`. |
| move(indexFrom, indexTo)      | Moves the item at position `indexFrom` to position `indexTo`. The associated item in the `datasource` are also moved |
| scroll(pixels)      | Scrolls the list +/- pixels specified in the direction of the primary axis |
| scrollTo(id, value)      | Scrolls the list to the item with the specified id and value (if supplied). Can be 'top', 'bottom', 'start' or 'end'  |