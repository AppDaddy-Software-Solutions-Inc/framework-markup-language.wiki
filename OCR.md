## Overview  <!-- omit in toc -->
The [`OCR`] databroker is a custom URL that returns OCR data that is read on the device or via a file. It can be accessed by using the url="ocr:\\\\LocalHost?" in the [DATABROKER] widget, and triggered by using the fire('ID') event.

#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
		- [Parent:](#parent)
		- [Children:](#children)
- [Widget Attributes](#widget-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*fig. b*)](#fig-b)
	- [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`OCR`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Filter) databroker is used to read, access, and display ocr data within a template. It uses the same `Properties` as [`DATABROKER`].

#### Ideals:
 - To interpret a document and access its data from a device.

#### Restrictions: 
 - OCR can be accessed by whole document, line, or body via an index.


## Bindings

| Name    | Type    |  Description  | 
|---------|---------|:-------------:|
| body | String  | The body of the document.  |
| line  | String  | The lines of the document called by DB.line:#. |
| Word | String  | The words of the document called by DB.word#. To fetch a word in a line, DB.word#:# |


## Examples


```xml
<DATABROKER id="DB1" url="ocr://localhost"/>

<CARD width="100%">

        <TEXT label="Read Result Line (line1): {DB1.line:1}" color="black" size="11"/>
        <TEXT label="Read Result Line (line2): {DB1.line:2}" color="black" size="11"/>
        <TEXT label="Read Result Line (line3): {DB1.line:3}" color="black" size="11"/>
        <TEXT label="Read Result Line (line4): {DB1.line:4}" color="black" size="11"/>

         <TEXT label="Read Result Word (line2, word2): {DB1.word2:2}" color="black" size="11"/>
        <TEXT label="Read Result Word (line1, word1): {DB1.word1:1}" color="black" size="11"/>
</CARD>
```

### Other Widgets You May Find Useful
- [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker)
- [`CALC`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Calc)
- [`PIVOT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Pivot)
- [`SORT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Sort)