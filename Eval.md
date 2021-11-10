## Overview

The  `eval()` [`EVENT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) allows for evaluation of expressions within the `eval()` statement and a return of data, or execution of other nested events. `Eval()` can use conditional operator statements within it, as well as simple checks to return true false and calculations. `Eval()` has its own set of internal events that can be used to further assist operations. `Eval()` can also be declared with `=statement` opposed to `eval(statement)`.

<br/>



#### Table Of Contents

- [Overview](#overview)
		- [Table Of Contents](#table-of-contents)
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Attributes](#attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*img. a*)](#img-a)
	- [Other Widgets You May Find Useful:](#other-widgets-you-may-find-useful)

<br/>


## Usage
- To evaluate an expression.
- To create a function.


#### Ideals:
- Multiple conditional operators in eval can be nested to provide if else expressions.

#### Restrictions:
-`eval()` will assume the first part of the equation is a string, and anything following the ? is its own type. For return types of String, ensure the value is 'wrapped in single quotes'. 



<br/>
<br/>


## Operators
| Name            | Type   | Description | 
|-----------------|--------|-------------|
| number(value, currency, compact, semicompact)  | double, bool, bool, optional bool | Outputs double numbers as formatted strings, such as adding the dollar ($) in front for currency, adding commas between the thousandths or compacting 1000000 down to 1M or semi compacting it to 1 million.  |
| round(value, precision, pad)  | double, int, bool | Rounds the value to the nearest digit before(-) or after (+) the decimal, and adds padding of trailing 0's. |
| truncate(value, precision, pad)      | double, int, bool | Truncates the value to the nearest digit before(-) or after (+) the decimal, and adds padding of trailing 0's. |
| substring(value, start index, stop index)  | string, int, int | Trims the string to the specified index. Includes the start index excludes the stop index. |
| mod(value, divisor)    | double, int, int  |  Returns the modulus of the value. |
| floor(value)  | Int  |  Returns the largest integer less than or equal to the value. |
| ceil(value)    | Int   | Returns the largest integer greater than or equal to the value. |
| isNumeric(value)  | any  |  Returns true if the value is numeric. |
| isnull(value)  | any | Returns true if the value is null. |
| contains(value, string pattern)    | String, String   | Returns true if the value contains the string pattern. |
| startsWith(value, string pattern)    | String, String   | Returns true if the value starts with the string pattern. |
| endsWith(value, string pattern)    | String, String   | Returns true if the value ends with the string pattern. |
| toLower(value)  | String  | Converts the value to lowercase. |
| toUpper(value)  | String |   Converts the value to uppercase. |
| toBoolean(value)  | String | Can take `no`, `yes`, `0`, `1` and convert it to `false` or `true`. |
| sin  | n/a |  The sin. |
| cos  | n/a  | The cosine. |
| pi  | n/a | The value pi. |


<br/>
<br/>


## Examples
<br/>

```xml
<VAR id="isred" value="true"/>
<TEXT color="eval({isred}?'red':'green')" label="amired"/>
```
###### (*fig. a*)
An `eval()` returning a color string based on a variables value. 
<br/>
<br/>



```xml
<DATAROW id="datarow" color="eval(mod({datarow.index}, 2)==0?'#0AFF0000':'#0A0000FF')"/>
```
###### (*fig. b*)
An `eval()` setting a [DATAROW] widgets color to alternating based on the modulus of the index. 

<br/>
<br/>

```xml
<TEXT value="eval(round(123.4, 2, true))"/>
<TEXT value="=round(123.4, 2, true))" />
```
###### (*fig. c*)
Both ways to round with an `eval()` and return the value 123.40. 


<br/>
<br/>

```xml
<TEMPLATE>
<VAR id="inputvalue" value="Hello"/>
<TEXT color="eval(contains('{inputvalue}', 'He')?'green':'red')" label="Succeeded?"/>
</TEMPLATE>
```
###### (*fig. d*)
An `eval()` setting the texts color to green using `contains()` if the input variable contains 'He'. 


<br/>
<br/>

```xml
<TEMPLATE>
<VAR id="inputvalue" value="HelloThereHi"/>
<TEXT color="black" label="eval(substring('{inputvalue}', 5, 10))"/>
</TEMPLATE>
```
###### (*fig. e*)
An `eval()` with a `substring()` returning the word 'There'. 


<br/>
<br/>
<br/>



### Other Widgets You May Find Useful:
- [Locations Widget](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Locations-Widget)
- [Databroker Widget]()
- [Framework Widgets](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Framework-Wrapped-Widgets)
<br/>
<br/>
<br/>