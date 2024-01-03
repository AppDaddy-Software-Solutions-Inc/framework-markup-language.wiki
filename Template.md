## Template :: [Box](./Box)

The [`<FML/>`](./Template) template is the outermost widget that wraps the FML template. The [`TEMPLATE`](./Template) places its children in a [`STACK`](./STACK) by default, and can therefore use [`POSITIONED`](./Stack#positioned). TEMPLATE has its own local binding of `{TEMPLATE.attribute}` without needing to use the `ID`.

#### Ideals:
- Recommended to use the `title` and `version` attributes even though they are not mandatory.

#### Restrictions:
- The [`<FML/>`](./Template) element is required in every template to be the most outer wrapper.
- The [`<FML/>`](./Template) widget is not inserted when using [`INCLUDE`](./Include) and will place the children it wraps where the [`INCLUDE`](./Include) is called, but it is still required in every FML template file.
- [`<FML/>`](./Template) may only be the outer layer, and has direct children like [`<HEADER/>`](./Header), [`<FOOTER/>`](./Footer) and [`<DRAWER/>`](./Drawer).

## Attributes :: [Box](./Box)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|----------|
| title | string  | ''  | The title of the template, recommended to always set for platform accessibility. In web, the browsers tab title is set to this value | |
| version | string  | ''  | The template version number | |
| linkable | boolean  | single page application ? false : true | Allows user to navigate directly to the page via its url otherwise the home page is displayed | |
| rights | int  | n/a  | If a page has a rights value the USER must have equal or greater value to view the page see [authentication](./Authentication) | |
| orientation | string  |  | Applies to mobile devices only. Values are "landscape", "potrait", or "all". | |

## Properties :: [Box](./Box)
| Name            | Type   | Description |
|-----------------|--------|-------------|
| index           | int    | The position of the page in the stack where zero denotes the top of stack (tos) (active page), 1 is the page below, 2 ... | 

## Events :: [Box](./Box)
| Name            | Description |
|-----------------|-------------|
| onstart | Triggers the event string when the template is first opened |
| onreturn | Triggers the event string when the template is returned back to |

## Methods :: [Box](./Box)
| Name            | Type   | Description |
|-----------------|--------|-------------|
|                 |        |             |


## Examples

```xml
<FML title="Home Portal" version="1.0" onstart="toast('Successfully Connected');">
    <CENTER>
        <TEXT>Home Portal</TEXT>
    </CENTER>
</FML>
```

## Other Widgets You May Find Useful:
- [`HEADER`](./Header)
- [`FOOTER`](./Footer)
- [`STACK`](./Stack)
- [`POSITIONED`](./Stack#positioned)
- [`INCLUDE`](./Include)

