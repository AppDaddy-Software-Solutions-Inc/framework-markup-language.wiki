## Overview

The  `eval` [`EVENT`](./Event) allows for evaluation of expressions within the `eval` statement and a return of data, or execution of other nested events. Eval is denoted by beginning an attribute string with `=`. `Eval` can use conditional operator statements within it, as well as simple checks to return true false and calculations. `Eval` has its own set of internal events that can be used to further assist operations. All event based attributes such as `onclick` are inherently Evals, so an = is not required.

#### Restrictions:
- `eval` will autotype all data being passed through it via a binding. Non-bound Strings should be denoted with `''`
- An event should only be returned to an attribute that accepts an event such as onclick.
- A return type should match that of the expected attribute.
- You cannot return multiple types from a single condition (ie. event and a string).
- Null will fail to evaluate, and in the case of a Ternary statement, default to the false case. In the case of an eval that is not ternary, the attribute will be null. This will lead to the attribute containing the eval defaulting to its null case. To handle this, we can use the null aware operator `??`.

## Operators
| Name    | Type   | Description | 
|-----------------|--------|-------------|
| +     | addition |  Adds to operands. |
| -     | subtraction | Subtracts to operands. |
| *     | multiplication  | Multiplies to operands. |
| /     | division | Divides two operands. |
| !     | Logical Negotiation |  Returns the reversed meaning of operand. |
| ??    | Null Aware | `left ?? right` returns right if left is null. |
| \|\|  | Logical OR | Returns true if either or both operands are true, returns false otherwise.  |
| &&    | Logical AND | Returns true if both operands are true, returns false otherwise. |
| \|    | Binary OR | Preforms bitwise OR on two operands. |
| ^     | Binary XOR | Preforms bitwise XOR on two operands. |
| &     | Binary AND | Compares each bit of the first operand to the corresponding bit of the second operand. If both bits are 1, the corresponding result bit is set to 1. Otherwise, the corresponding result bit is set to 0. |
| ==    | Equal To | Returns true if left equals right. |
| !=    | Not Equal To  |  Returns true if left does not equal right. |
| <=    | Less Than or Equal To |  Returns true if left is less than or equal to right. |
| >=    | Greater Than or Equal To | Returns true if left is greater than or equal to right. |
| <     | Less Than |  Returns true if left is less than right. |
| >     | Greater Than | Returns true if left is greater than right. |
| <<    | Left Shift |  Shifts a binary representation to b bits to left and inserting 0 from right. |
| >>    | Right Shift | Shifts a binary representation to b bits to left and inserting 0 from left. |
| %     | Modulus  | Gives the remainder of two operands. |

## Functions

<table id="functions">

<tr><td colspan="2"><h3>Logical</h3></td></tr>

<tr>
<td>
<b>case</b>(
$${\color{blue}dynamic}$$ value, 
[
$${\color{blue}dynamic}$$ case1, $${\color{blue}dynamic}$$ return1, 
$${\color{blue}dynamic}$$ case2, $${\color{blue}dynamic}$$ return2, 
... ,
$${\color{blue}dynamic}$$ case10, $${\color{blue}dynamic}$$ return10
])
→ $${\color{blue}dynamic}$$
</td>
<td>
Attempts to match the binding value to a case value and returns a value from that case
</td>
</tr>

<tr>
<td>
<b>contains</b>(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}string}$$  pattern)
→ $${\color{blue}bool}$$
</td>
<td>
Returns true if the value contains the string pattern. 
</td>
</tr>

<tr>
<td>
<b>endsWith</b>(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}string}$$ pattern
)
→ $${\color{blue}bool}$$
</td>
<td>
Returns true if **value** ends with the **pattern** specified.
</td>
</tr>

<tr>
<td>
<b>if</b>(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}dynamic}$$ valueTrue, 
$${\color{blue}dynamic}$$ valueFalse
)
→ $${\color{blue}dynamic}$$
</td></td>
<td>
Returns **valueTrue** if **value** is true, otherwise **valueFalse**
</td>
</tr>

<tr>
<td>
<b>isBool</b>(
$${\color{blue}dynamic}$$ value
)
→ $${\color{blue}bool}$$</td>
<td>
Returns true if *value* is a **boolean** value. 
</td>
</tr>

<tr>
<td>
<b>isNull</b>(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}bool}$$
</td>
<td>
Returns true if **value** is null. 
</td>
</tr>

<tr>
<td>
<b>noe</b>(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}bool}$$
</td>
<td>
Returns true if **value** is null, an empty string or a string of white space.
</td>
</tr>

<tr>
<td>
<b>nvl</b>(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}dynamic}$$ defaultvalue
)
→ $${\color{blue}dynamic}$$
</td>
<td>
If value is null replace value with defaultvalue. 
</td>
</tr>

<tr>
<td>
<b>isNumeric</b>(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}bool}$$
</td>
<td>
Returns true if the value is numeric. 
</td>
</tr>

<tr><td colspan="2"><h3>Math</h3></td></tr>

<td>
<b>abs</b>(
$${\color{blue}dynamic}$$ value
)
→ $${\color{blue}int}$$
</td>
<td>
Converts **value** to *numeric* and returns its absolute value 
</td>
</tr>

<tr>
<td>
ceil(
$${\color{blue}dynamic}$$ value
)
→ $${\color{blue}int}$$
</td>
<td>
Converts <b>value</b> to <b>numeric</b> and returns the largest integer greater than or equal to the value. 
</td>
</tr>

<tr>
<td>
cos(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}double}$$
</td>
<td>
Converts **value** to *numeric* and returns its cosine 
</td>
</tr>

<tr>
<td>
floor(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}int}$$
</td>
<td>
Converts **value** to *numeric* and returns the largest integer less than or equal to the value. 
</td>
</tr>

<tr>
<td>
pi
→ $${\color{blue}double}$$
</td>
<td>
The value pi. 
</td>
</tr>

<tr>
<td>
round(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}int}$$ precision, 
$${\color{blue}bool}$$ pad
)  
→ $${\color{blue}int}$$
</td>
<td>
Converts **value** to *numeric* and returns value rounded to the nearest digit before(-) or after (+) the decimal, and adds padding of trailing 0's. 
</td>
</tr>

<tr>
<td>
mod(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}int}$$ divisor
) 
→ $${\color{blue}int}$$
</td>
<td>
Converts **value** to *numeric* and returns the remainder of the value divided by the *divisor* 
</td>
</tr>

<tr><td colspan="2"><h3>String</h3></td></tr>

<tr>
<td>
join(
$${\color{blue}dynamic}$$ value, 
[
$${\color{blue}dynamic}$$ value1, 
$${\color{blue}dynamic}$$ value2, 
... , 
$${\color{blue}dynamic}$$ value9)
]
) 
→ $${\color{blue}string}$$
</td>
<td>
Converts **value** to *string* and appends *value1* through *value9* converted to *string* 
</td>
</tr>

<tr>
<td>
length(
$${\color{blue}dynamic}$$ value
)
→ $${\color{blue}int}$$
</td>
<td>
Measures the length of the passed value.  If value is a *list* it returns the length of the list. If value is a $${\color{blue}dynamic}$$ returns the length of the string, otherwise returns length of **value** converted to *string*  
</td>
</tr>

<tr>
<td>
split(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}string}$$ character, 
$${\color{blue}int}$$ index
)
→ $${\color{blue}string}$$</td>
<td>
Converts **value** to *string* and returns the index of the string after splitting by character pattern. 
</td>
</tr>

<tr>
<td>
startsWith(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}string}$$ pattern
) 
→ $${\color{blue}bool}$$ 
</td>
<td>
Returns true if the value starts with the string pattern. 
</td>
</tr>

<tr>
<td>
substring(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}int}$$ fromIndex, 
$${\color{blue}dynamic}$$ toIndex
) 
→ $${\color{blue}string}$$ 
</td>
<td>
Trims the string to the specified index. Includes the start index excludes the stop index. 
</td>
</tr>

<tr>
<td>
replace(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}string}$$ pattern, 
$${\color{blue}string}$$ replacewith
) 
→ $${\color{blue}string}$$ 
</td>
<td>
Replace all pattern matched value within a string value with a replace value 
</td>
</tr>

<tr><td colspan="2"><h3>Conversion & Formatting</h3></td></tr>

<tr>
<td>
number(
value, 
currency, 
compact, 
semicompact
)  
→ $${\color{blue}double}$$ 
</td>
<td>
Outputs double numbers as formatted strings, such as adding the dollar ($) in front for currency, adding commas between the thousandths or compacting 1000000 down to 1M or semi compacting it to 1 million.  
</td>
</tr>

<tr>
<td>
toBool(
value
)
→ $${\color{blue}bool}$$ 
</td>
<td>
Can take `no`, `yes`, `0`, `1` and convert it to `false` or `true`. 
</td>
</tr>

<tr>
<td>
toDate(
value, 
inputFormat, 
outputformat) 
→ $${\color{blue}string}$$ </td>
<td>
Converts a datetime format ie: toDate('2023-1-1T16:20:59.001', 'YYYY-MM-dd HH:mm:ss', 'YYYY-MM-dd HH:mm:ss') returns '2023/01/01 16:20:59' 
</td>
</tr>

<tr>
<td>
toLower(
value
)  
→ $${\color{blue}string}$$ 
</td>
<td>
Converts the value to lowercase. 
</td>
</tr>

<tr>
<td>
toNum(
value
)
→ $${\color{blue}numeric}$$ 
</td>
<td>
Change a string value to a number 
</td>
</tr>

<tr>
<td>
toStr(
value
) 
→ $${\color{blue}string}$$ 
</td>
<td>
Change a value to a string 

<tr>
<td>
toUpper(
value
)  
→ $${\color{blue}string}$$ 
</td>
<td>
Converts the value to uppercase. 
</td>
</tr>

<tr>
<td>
truncate(
value, 
precision, 
pad) 
→ $${\color{blue}double}$$ 
</td>
<td>
Truncates the value to the nearest digit before(-) or after (+) the decimal, and adds padding of trailing 0's. 
</td>
</tr>

<tr><td colspan="2"><h3>Other</h3></td></tr>

<tr>
<td>
<pkg>.<method>(
p1, 
p2, 
...
, 
pn)  
</td>
<td>
Calls the plugin method `<method>` in [`<PACKAGE id="<pkg>"/>`](./Package) and returns the dynamic result. 
</td>
</tr>

</table>

    'abs': _abs,
    'acos': acos,
    'addtime': _addTime,
    'asin': asin,
    'atan': atan,
    'bit': _bit,
    'bytes': _bytes,
    'case': _case,
    'ceil': _ceil,
    'contains': _contains,
    'cos': cos,
    'decode': _decode,
    'decrypt': _decrypt,
    'distance': _distance,
    'elementat': _elementAt,
    'encode': _encode,
    'encrypt': _encrypt,
    'endswith': _endsWith,
    'floor': _floor,
    'hash': _hash,
    'indexof': _indexOf,
    'if': _if,
    'isafter': _isAfter,
    'isbefore': _isBefore,
    'isbool': _isBool,
    'isboolean': _isBool,
    'isphone': _isValidPhone,
    'iscard': _isValidCreditCard,
    'ispassword': _isValidPassword,
    'isemail': _isValidEmail,
    'isexpirydate': _isValidExpiryDate,
    'isnull': _isNull,
    'isnullorempty': _isNullOrEmpty,
    'isnum': _isNumeric,
    'isnumeric': _isNumeric,
    'join': _join,
    'length': _length,
    'lpad': _lpad,
    'rpad': _rpad,
    'mod': _mod,
    'noe': _isNullOrEmpty,
    'number': _number,
    'nvl': _nvl,
    'pi': () => pi,
    'regex': _regex,
    'replace': _replace,
    'round': _round,
    'sin': sin,
    'split': _split,
    'startswith': _startsWith,
    'substring': _substring,
    'subtracttime': _subtractTime,
    'tan': tan,
    'timebetween': _timeBetween,
    'tobool': _toBool,
    'toboolean': _toBool,
    'todate': _toDate,
    'toepoch': _toEpoch,
    'tohex': _toHex,
    'toint': _toInt,
    'tojson': _toJson,
    'tolower': _toLower,
    'tonum': _toNum,
    'tonumber': _toNum,
    'todouble': _toDouble,
    'tostr': _toString,
    'tostring': _toString,
    'toupper': _toUpper,
    'toxml': _toXml,
    'truncate': _truncate,


## Examples

###### (*fig. a*)
An `eval` returning a color string based on a variables value. 
```xml
<VAR id="isred" value="true"/>
<TEXT color="={isred}?red:green" label="Am I Red?"/>
```

###### (*fig. b*)
An `eval()` setting a [TABLEROW](./Table#tr-table-row-widget-attributes) widgets color to alternating based on the modulus of the index. 
```xml
<TABLEROW id="datarow" color="=mod({datarow.index}, 2)==0?#0AFF0000:#0A0000FF"/>
```

###### (*fig. c*)
Round and return the value 123.40. 
```xml
<TEXT value="=round(123.4, 2, true))" />
```

###### (*fig. d*)
An `eval` setting the texts color to green using `contains()` if the input variable contains 'He'. 
```xml
<FML>
	<VAR id="inputvalue" value="Hello"/>
	<TEXT color="=contains({inputvalue}, He)?green:red" label="Succeeded?"/>
</FML>
```

###### (*fig. e*)
An `eval` with a `substring()` returning the word 'There'. 
```xml
<FML>
	<VAR id="inputvalue" value="HelloThereHi"/>
	<TEXT color="black" label="=substring('{inputvalue}', 5, 10)"/>
</FML>
```

## Other Widgets You May Find Useful:
- [Datasources](./Datasources)

