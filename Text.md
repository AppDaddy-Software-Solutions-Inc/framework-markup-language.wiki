## Overview  <!-- omit in toc -->
The [`TEXT`](./text) element creates a text widget that displays stylized characters or emojis. Some widgets provide ways to add a label or title that automatically formats a string of text for you; the [`TEXT`](./Text) element is for adding a text string anywhere with a much higher degree of styling and formatting configured by its parameters. To mix differing styles within the same run of text, each [`TEXT`](./Text) widget can be concatenated together using [`SPAN`](./Span).

#### Table of Contents <!-- omit in toc -->
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Character Restrictions:](#character-restrictions)
    - [Children:](#children)
- [Text Widget Parameters](#text-widget-parameters)
- [Inline Styling Parameters](#inline-styling-parameters)
- [Examples](#examples)
    - [Character Restrictions within a `TEXT` element string](#character-restrictions-within-a-text-element-string)
    - [Style and Theme Examples](#style-and-theme-examples)
    - [Theme and Style within a SPAN](#theme-and-style-within-a-span)

## Usage
By default [`TEXT`](./Text) uses the base theme and style which matches the rest of your app and is intended for outputting general text. It can be easily modified using a few parameters to adjust it for its purpose such as a title, subscript, emphasis, etc. The parameters apply to the full string of text within the element tags so to highlight a single word in a paragraph with italics you need to use [inline styling](#inline-styling-parameters) or break the text into multiple customized [`TEXT`](./Text) element wrappers.

You can use the `value` parameter for short text with regular alphanumeric characters. If you need to write a string containing [restricted characters](#character-restrictions) wrap the string within the `<TEXT><![CDATA[` `]]</TEXT>` element tags or use the [encoded values](#character-restrictions) for the characters.

If multiple [`TEXT`](./Text) styles, colors, or sizes are required within the same body, [`SPAN`](./Span) can be used as the parent to multiple [`TEXT`](./text) widgets. [`SPAN`](./Span)'s attributes will override the default attributes on the individual [`TEXT`](./Text) widgets if not set. The alignment attributes of [`TEXT`](./Text) will be ignored when within a `SPAN`, allowing the `SPAN` to align all of its `TEXT` children using its own attribute.

#### Ideals:
 - When using different styles ensure consistency with other similar texts, if you used `h2` for a title text on the previous page then follow style with `h2` as the title text on all pages.

#### Character Restrictions:

> **`"`** - must be inside `TEXT` element or encoded using `&quot;`

> **`'`** - must be inside `TEXT` element or encoded using `&apos;`

> **`&`** - must be inside `TEXT` element wrapped by `CDATA`, or encoded using `&amp;`

> **`<`** - must be inside `TEXT` element wrapped by `CDATA`, or encoded using `&lt;`

> **`>`** - must be inside `TEXT` element wrapped by `CDATA`, or encoded using `&gt;`

For restrictions workaround see [(*Character Restrictions*)](#character-restrictions-within-a-text-element-string)

#### Children:
- n/a

## Text Widget Parameters

| Name    | Type    | Default | Description | Req | Span |
|---------|---------|---------|-------------|-----|:----:|
| id              | string   | null   | The id of the widget used for [Databinding](./Databinding-Basics). | | x |
| visible          | bool | true | If the widget is visible on the screen. | | x |
| width           | int / %    | null   | The width of the widget. | | x |
| label/value | string |  | The text string, which can also be put directly inside the element | | |
| theme | string | default | The theme of the text, default / primary / accent | | |
| style | string | bodytext2 | The style of the text, see [(*Theming and Styling*)](#style-and-theme-examples) for options | | |
| font | string | Roboto | The font used for the text. Most [Google Fonts](https://fonts.google.com/) can be used (case sensitive) | | x |
| size | int | follows theme.style | font size | | x |
| color | Color | follows theme.style | font color | | x |
| halign | string | left | Specifies the horizontal body alignment of the text: left right center justify | | x |
| valign | string | none | Specifies the vertical line alignment of the text: baseline, middle, sub, super, top, bottom, texttop, textbottom, | | x |
| bold | boolean | follows theme.style | bold font | | x |
| italic | boolean | follows theme.style | italic font | | x |
| underline | boolean | follows theme.style | underline font | | x |
| elevation | int | 0 | adds shadow to the text | | x |
| shadowx | int | 2 | the x offset of the shadow | | x |
| shadowy | int | 2 | the y offset of the shadow | | x |
| shadowcolor | Color | Opaque Grey | the color of the shadow | | x |
| weight | int | 2 | the y offset of the shadow | | x |
| decoration | string | null | The attribute controlling the decoration: underline, strikethrough, overline. | | x |
| decorationweight | double | null | The decoration weight. | | x |
| decorationcolor | Color | black | the color of the decoration | | x |
| decorationstyle | string | none | Specifies the style of text decorations: none, left, right, center, justify. | | x |
| raw | bool | false | If the text will use inline markdown styling or not. | | |
| wordspace | double | 1.0 | Sets the space between words. | | x |
| letterspace | double |  1.0 | Sets the space between individual characters. | | x |
| lineheight | double | 1.0 | Specifies the height of each line independent of the font. | | x |
| overflow | string | wrap | Specifies the overflow behavior of text: wrap, ellipses, fade , clip. | | x |

## Inline Styling Parameters

| Name    | Type    | Description |
|---------|---------|:---:|
| \n | newline |  | Creates a newline. |
| \t | tab | Creates a 4 space tab. |
| \*value\* | bold | Makes the segment bold. |
| \*\*value\*\* | italic | Makes the segment italic |
| ^^value^^ | subscript | Makes the segment subscript |
| ^value^ | superscript | Makes the segment superscript |
| \_value\_ | underline | Adds an underline to the segment. Color, type and size can be controlled. |
| \_\_value\_\_ | overline | Adds an overline to the segment. Color, type and size can be controlled. |
| \_\_\_value\_\_\_ | strikethrough | Adds a strikethrough to the segment. Color, type and size can be controlled. |
| \:name\: | markdown emoji | adds any markdown emoji to the text. A list on all emojis can be found [here](https://gist.github.com/rxaviers/7360908) |

## Examples

![Text Customization](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/text.png)

#### Character Restrictions within a `TEXT` element string
```xml
<TEXT label="All alphanumeric characters are valid, and most symbols."/>

<TEXT>"Quotes", (either " or ') are only valid wrapped inside the 'TEXT' element.</TEXT>

<TEXT>
    <![CDATA[Invalid symbols: &, < and > can only be used unencoded within this special tag.]]>
</TEXT>
```

#### Style and Theme Examples
```xml
<COLUMN>
    <TEXT theme="primary" style="h1">h1</TEXT>
    <TEXT theme="default" style="h2">h2</TEXT>
    <TEXT style="h3">h3</TEXT>
</COLUMN>
<COLUMN>
    <TEXT style="h4">h4</TEXT>
    <TEXT style="h5">h5</TEXT>
    <TEXT style="h6">h6 or headline#</TEXT>
    <TEXT style="caption">caption</TEXT>
    <TEXT style="bodytext1">bodytext1/body1/b1</TEXT>
    <TEXT style="bodytext2">bodytext2/body2/b2</TEXT>
    <BUTTON color="black"><TEXT theme="accent" style="button">button</TEXT></BUTTON>
    <ROW><TEXT>Default text beside an </TEXT><TEXT style="overline" bold="true">overline</TEXT></ROW>
</COLUMN>
```

![Image Example of text style and theme](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/TEXT-IMGA.png)

#### Theme and Style within a SPAN
```xml
<FML>
    <SPAN>
        <TEXT theme="primary" style="h1">h1</TEXT>
        <TEXT theme="default" color="red" style="h2">h2</TEXT>
        <TEXT style="h3">h3</TEXT>
        <TEXT style="h4">h4</TEXT>
        <TEXT style="h5">h5</TEXT>
        <TEXT style="h6" color="blue">h6 or headline#</TEXT>
        <TEXT style="caption">caption</TEXT>
        <TEXT style="bodytext1">bodytext1/body1/b1</TEXT>
        <TEXT style="bodytext2">bodytext2/body2/b2</TEXT>
    </SPAN>
</FML>
```

![Image Example of SPAN](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/SPAN-figa.png)


![logo](https://fml.dev/assets/images/wiki-show-example.png) [See it in Action](https://fml.dev/#/assets/templates/examples/text-example1.xml?title=Text&nbsp;Example1)
