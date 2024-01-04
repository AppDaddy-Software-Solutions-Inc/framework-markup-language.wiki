## Table Row :: [Box](./Box)

## Overview  <!-- omit in toc -->
The [`TR`](./Table-Row) widget defines a row in either the table header or table body.

## Attributes :: [Box](./Box) (inherited attributes)
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|


    oncomplete  = Xml.get(node: xml, tag: 'oncomplete');
    onclick     = Xml.get(node: xml, tag: 'onclick');
    postbrokers = Xml.attribute(node: xml, tag: 'postbroker');
    onInsert    = Xml.get(node: xml, tag: 'onInsert');
    onDelete    = Xml.get(node: xml, tag: 'onDelete');

### Other Documentation You May Find Useful
- [`<TABLE/>` - Table](./Table)
- [`<TH/>` - Header](./Table-Header)
- [`<TD/>` - Cell](./Table-Row-Cell)
- [`<TF/>` - Footer](./Table-Footer)