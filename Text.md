## Overview  <!-- omit in toc -->
The [`TEXT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/text) element creates a text widget that displays text. Some widgets provide ways to add a label or title that automatically formats a string of text for you; the `TEXT` element is for adding a text string anywhere with any degree of styling and formatting set by parameters.

#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Character Restrictions:](#character-restrictions)
    - [Children:](#children)
- [Widget Parameters](#widget-parameters)
- [Inline Styling Parameters](#inline-styling-parameters)
- [Examples](#examples)
    - [Character Restrictions within a `TEXT` element string](#character-restrictions-within-a-text-element-string)
        - [(*fig. a*)](#fig-a)
    - [Style and Theme](#style-and-theme)
        - [(*fig. b*)](#fig-b)
        - [(*img. b*)](#img-b)

## Usage
By default `TEXT` uses the base theme and style which matches the rest of your app and is intended for outputting general text strings. It can be easily modified using a few parameters to adjust it for its purpose such as a title, subscript, emphasis, etc. The parameters apply to the full string of text within the element tags so to highlight a single word in a paragraph with italics you need to give it its own `TEXT` element wrapper.

You can use the `value` parameter for short text with regular alphanumeric characters, if you need to write a complex string with other characters wrap the string within the `<TEXT><![CDATA[` `]]</TEXT>` element tags. [(*fig. a*)](#fig-a)

#### Ideals:
 - Avoid using `theme` emphasis purposes, it should be used primarily based on the background that your `TEXT` will be on, this ensures your text design will be consistent with the rest of your application.
 - When using different styles ensure consistency with your other usages, if you used `h2` for a title text on the previous page then follow style with `h2` as the title text on the current page.
 - Sparingly using overriding parameters (all parameter aside from style, theme and label) as they will be less fluid with the widget design and function.

#### Character Restrictions:

> **`"`** - must be inside `TEXT` element or encoded using `&quot;`

> **`'`** - must be inside `TEXT` element or encoded using `&apos;`

> **`&`** - must be inside `TEXT` element wrapped by `CDATA`, or encoded using `&amp;`

> **`<`** - must be inside `TEXT` element wrapped by `CDATA`, or encoded using `&lt;`

> **`>`** - must be inside `TEXT` element wrapped by `CDATA`, or encoded using `&gt;`

For restrictions example see [(*fig. a*)](#fig-a)

#### Children:
- n/a

## Widget Parameters

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| label | String |  | The text string, which can also be put directly inside the element | |
| theme | String | default | The theme of the text, default / primary / accent | |
| style | String | bodytext2 | The style of the text, see [(*fig. b*)](#fig-b) for options | |
| font | String | roboto | The font used for the text. Any google font can be named. | |
| size | int | follows theme.style | font size | |
| color | Color | follows theme.style | font color | |
| halign | string | left | Specifies the horizontal body alignment of the text: left right center justify | |
| valign | string | none | Specifies the vertical line alignment of the text: baseline, middle, sub, super, top, bottom, texttop, textbottom, | |
| bold | Boolean | follows theme.style | bold font | |
| italic | Boolean | follows theme.style | italic font | |
| underline | Boolean | follows theme.style | underline font | |
| elevation | int | 0 | adds shadow to the text | |
| shadowx | int | 2 | the x offset of the shadow | |
| shadowy | int | 2 | the y offset of the shadow | |
| shadowcolor | Color | Opaque Grey | the color of the shadow | |
| weight | int | 2 | the y offset of the shadow | |
| decoration | string | null | The attribute controlling the decoration: underline, strikethrough, overline. | |
| decorationweight | double | null | The decoration weight. | |
| decorationcolor | Color | black | the color of the decoration | |
| decorationstyle | string | none | Specifies the style of text decorations: none, left, right, center, justify. | |
| raw | bool | false | If the text will use inline markdown styling or not. | |
| wordspace | double | 1.0 | Sets the space between words. | |
| letterspace | double |  1.0 | Sets the space between individual characters. | |
| lineheight | double | 1.0 | Specifies the height of each line independent of the font. | |
| overflow | string | wrap | Specifies the overflow behavior of text: wrap, ellipses, fade ,clip. | |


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
| \:name\: | markdown emoji | adds any markdown emoji to the text. [A list can be found here.](https://www.npmjs.com/package/emoji-store?activeTab=readme) |

## Examples

#### Character Restrictions within a `TEXT` element string
###### (*fig. a*)
```xml
<TEXT label="All alphanumeric characters are valid, and most symbols."/>

<TEXT>"Quotes", (either " or ') are only valid wrapped inside the 'TEXT' element.</TEXT>

<TEXT>
    <![CDATA[Invalid symbols: &, < and > can only be used within this special tag.]]>
</TEXT>

<TEXT>
    <![CDATA[
        Furthermore any text can go here unrestricted so long as it does not contain:
        ending double closed square brackets followed immediately by a right angle bracket
    ]]>
</TEXT>
```

#### Style and Theme
###### (*fig. b*) 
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
see [(*img. b*)](#img-a)

###### (*img. b*)
![Image Example of text style and theme](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/TEXT-IMGA.png)

see [(*fig. b*)](#fig-b)

