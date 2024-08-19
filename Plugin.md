## PLUGIN : [ViewableWidget](./ViewableWidget)

The `<PLUGIN/>` or `<WIDGET/>` element renders a dynamic widget from a user defined [`<PACKAGE/>`](./Package). To learn more about building dynamic content refer to the [`FLUTTER_EVAL`](https://pub.dev/packages/flutter_eval) package on 
`[Pub.dev]`(https://pub.dev).

## Attributes

| Name    | Type    | Default | Description |
|---------|---------|---------|-------------|
| plugin  | `<pkg>.<class>(p1,p2, ...pn)`  |         | Where `<pkg>` is the id of the [`<PACKAGE/>`](./Package), `<class>` is the class constructor and `(p1,p2, ... pn)`  are the passed parameters |
