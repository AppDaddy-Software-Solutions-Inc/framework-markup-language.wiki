## Overview

The  `eval` [`EVENT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Container-Widget) allows for evaluation of expressions within the `eval` statement and a return of data, or execution of other nested events. Eval is denoted by beginning an attribute string with `=`. `Eval` can use conditional operator statements within it, as well as simple checks to return true false and calculations. `Eval` has its own set of internal events that can be used to further assist operations. All event based attributes such as `onclick` are inherently Evals, so an = is not required.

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
- To return data.


#### Ideals:
- Multiple ternary operators in eval can be nested to provide if else expressions.

#### Restrictions:
- `eval` will autotype all data being passed through it via a binding. Non-bound Strings should be denoted with `''`
- An event should only be returned to an attribute that accepts an event such as onclick.
- A return type should match that of the expected attribute.
- You cannot return multiple types from a single condition (ie. event and a string).
- Null will fail to evaluate, and in the case of a Ternary statement, default to the false case. In the case of an eval that is not ternary, the attribute will be null. This will lead to the attribute containing the eval defaulting to its null case. To handle this, we can use the null aware operator `??`.



<br/>
<br/>

## Operators
| Name (escaped char)         | Type   | Description | 
|-----------------|--------|-------------|
| `\!` | Logical Negotiation |  Returns the reversed meaning of operand. |
| `??`   | Null Aware | `left ?? right` returns right if left is null. |
| `\|\|`  | Logical OR | Returns true if either or both operands are true, returns false otherwise.  |
| `&&` (&amp;&amp;)  | Logical AND | Returns true if both operands are true, returns false otherwise. |
| `\|`  | Binary OR | Preforms bitwise OR on two operands. |
| `^`    | Binary XOR | Preforms bitwise XOR on two operands. |
| `& (&amp;)`  | Binary AND | Compares each bit of the first operand to the corresponding bit of the second operand. If both bits are 1, the corresponding result bit is set to 1. Otherwise, the corresponding result bit is set to 0. |
| `==` | Equal To | Returns true if left equals right. |
| `!=`  | Not Equal To  |  Returns true if left does not equal right. |
| `<= (&lt;=)` | Less Than or Equal To |  Returns true if left is less than or equal to right. |
| `>= (&gt;=)` | Greater Than or Equal To | Returns true if left is greater than or equal to right. |
| `< (&lt;)` | Less Than |  Returns true if left is less than right. |
| `> (&gt;)` | Greater Than | Returns true if left is greater than right. |
| `<< (&lt;&lt;)` | Left Shift |  Shifts a binary representation to b bits to left and inserting 0 from right. |
| `>> (&gt;&lt;)` | Right Shift | Shifts a binary representation to b bits to left and inserting 0 from left. |
| `+` | addition |  Adds to operands. |
| `-` | subtraction | Subtracts to operands. |
| `*` | multiplication  | Multiplies to operands. |
| `/` | division | Divides two operands. |
| `%` | Modulus  | Gives the remainder of two operands. |


## Functions
| Name            | Type   | Description | 
|-----------------|--------|-------------|
| noe(value)    | string  |  true if the value is null or empty. |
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
<TEXT color="={isred}?red:green" label="amired"/>
```
###### (*fig. a*)
An `eval` returning a color string based on a variables value. 
<br/>
<br/>



```xml
<DATAROW id="datarow" color="=mod({datarow.index}, 2)==0?#0AFF0000:#0A0000FF"/>
```
###### (*fig. b*)
An `eval()` setting a [DATAROW] widgets color to alternating based on the modulus of the index. 

<br/>
<br/>

```xml
<TEXT value="=round(123.4, 2, true))" />
```
###### (*fig. c*)
Round and return the value 123.40. 


<br/>
<br/>

```xml
<TEMPLATE>
<VAR id="inputvalue" value="Hello"/>
<TEXT color="=contains({inputvalue}, He)?green:red" label="Succeeded?"/>
</TEMPLATE>
```
###### (*fig. d*)
An `eval` setting the texts color to green using `contains()` if the input variable contains 'He'. 


<br/>
<br/>

```xml
<TEMPLATE>
<VAR id="inputvalue" value="HelloThereHi"/>
<TEXT color="black" label="=substring('{inputvalue}', 5, 10)"/>
</TEMPLATE>
```
###### (*fig. e*)
An `eval` with a `substring()` returning the word 'There'. 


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