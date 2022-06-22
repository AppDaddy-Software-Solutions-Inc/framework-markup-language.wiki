## Resources
- Markdown Table Generator -  https://www.tablesgenerator.com/markdown_tables#
- Markdown Extension for VSCode - https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one
   - Preview: `Ctrl`+`Shift`+`K`+`V`
   - TOC: `Ctrl`+`Shift`+`P` type 'Markdown' > _Update Table of Contents_
- Github Markdown Guide - https://guides.github.com/features/mastering-markdown/

## Policies, Principles and Syntax
- Denote `ELEMENTS` with all uppercase and wrap with the ``` ` ``` code tag
- Denote `attributes` with all lowercase and wrap with the ``` ` ``` code tag
- If mentioning a widget inner link to the corresponding wiki page ex:  
```[`Documentation`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Documentation-Guidelines)``` displays: [`Documentation`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Documentation-Guidelines)
- add a fig. __ reference for each code block and image for referencing purposes. 

## Template

```
## Overview  <!-- omit in toc -->
A rough template for documentation to follow.



#### Table Of Contents  <!-- omit in toc -->
- [Overview](#overview)
    - [Table Of Contents](#table-of-contents)
- [Usage](#usage)
    - [Ideals:](#ideals)
    - [Restrictions](#restrictions)
        - [Children:](#children)
- [Attributes](#attributes)
- [Examples](#examples)
    - [fig. a](#figa)
    - [img. a](#imga)

    




## Usage




#### Ideals:
<!--
- Short and concise covering basics
- Recommendations considering real use-cases
- Consistent layout applicable to all widgets
-->

#### Restrictions: 
##### Children:
Input `Code` Widget
> Only Code type inputs allowed


## Widget Parameters

| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
|var name |var type | The default value of the variable | A brief description of the variables function |✔|
| visible | Boolean |   true  |             |     |



## Examples



![Image Example of code output below](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/example.png)
###### (*img. a*)
```xml
<CODE>
</CODE>
```
###### (*fig. a*)

<!--
A brief comment on the code / image displayed, with the figure number above for reference purposes. 
-->




### Other Widgets You May Find Useful:
- [A Link To Associated Widget]()
- [A Link To Associated Widget]()


```

## Images
You can upload images to the https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/tree/master/doc/img directory 

Embedding: `![Image Embed Example](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/example.png)` 