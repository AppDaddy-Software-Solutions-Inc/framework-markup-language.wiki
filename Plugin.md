## PLUGIN : [ViewableWidget](./ViewableWidget)

The `<PLUGIN/>` or `<WIDGET/>` element loads and compiles and renders a dynamic widget created from inline flutter `dart` code or downloaded from a remote source compiled to `.evc` byte code. To learn more about building dynamic content refer to the `[FLUTTER_VAL]`(https://pub.dev/packages/flutter_eval) package on 
`[Pub.dev]`(https://pub.dev).

## Attributes

| Name    | Type    | Default | Description |
|---------|---------|---------|-------------|
| url     | String  |         | The url of the .evc compiled `flutter` package |
| dart    | String  |         | The pre-compiled `flutter` package |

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

![Text Customization](https://fml.dev/images/docs/text.png)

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

![Image Example of text style and theme](https://fml.dev/images/docs/TEXT-IMGA.png)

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

![Image Example of SPAN](https://fml.dev/images/docs/SPAN-figa.png)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/text-example1.xml)
