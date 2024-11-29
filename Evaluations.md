## Overview

Evaluations are simply a string of one or <b>comma</b> ";" separated [events](./Events) or [widget](./Widgets) ***method** calls. Evaluations can contain widget [bindings](./DataBinding) as parameters.   

Evaluations always start with the ***equals*** "=" when specfied as a widget [attribute](./Widgets). Widget [events](./Events) are always treated as ***evaluations** and can omit the ***equals*** prefix.

All [events](./Events) or [widget](./Widgets) ***method** calls have a return value of ***boolean**. When an evaluation string contains more than one [event](./Events) or [method](./Widgets) call, each is evaluated in turn. If a evaluation returns ***false***, the evaluation terminates immediately and returns.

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
case
(
$${\color{blue}dynamic}$$ value, 
[
$${\color{blue}dynamic}$$ case1, $${\color{blue}dynamic}$$ return1, 
$${\color{blue}dynamic}$$ case2, $${\color{blue}dynamic}$$ return2, 
... ,
$${\color{blue}dynamic}$$ case10, $${\color{blue}dynamic}$$ return10
]
)
→ $${\color{blue}dynamic}$$
</td>
<td>
Attempts to match the binding value to a case value and returns a value from that case
</td>
</tr>

<tr>
<td>
if
(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}dynamic}$$ value2, 
$${\color{blue}dynamic}$$ value3
)
→ $${\color{blue}dynamic}$$
</td></td>
<td>
If <i><b>value</b></i> is <b>true</b> return <i><b>value2</b></i>, otherwise <i><b>value3</b></i>
</td>
</tr>

<tr>
<td>
isNull
(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}bool}$$
</td>
<td>
If <i><b>value</b></i> is <b>null</b> return <b>true</b>, otherwise <b>false</b>
</td>
</tr>

<tr>
<td>
isPhone
(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}bool}$$
</td>
<td>
Converts <i><b>value</b></i> to a <i>string</i> and returns <b>true</b> if <i><b>value</b></i> is formatted in a valid phone number format, otherwise <b>false</b>
</td>
</tr>

<tr>
<td>
isCard
(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}bool}$$
</td>
<td>
Converts <i><b>value</b></i> to a <i>string</i> and returns <b>true</b> if <i><b>value</b></i> is formatted in a valid credit card format, otherwise <b>false</b>
</td>
</tr>

<tr>
<td>
isEmail
(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}bool}$$
</td>
<td>
Converts <i><b>value</b></i> to a <i>string</i> and returns <b>true</b> if <i><b>value</b></i> is formatted in a valid email address format, otherwise <b>false</b>
</td>
</tr>

<tr>
<td>
noe
(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}bool}$$
</td>
<td>
If <i><b>value</b></i> is <b>null</b> or whitespace return <b>true</b>, otherwise <b>false</b>
</td>
</tr>

<tr>
<td>
nvl
(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}dynamic}$$ default
)
→ $${\color{blue}dynamic}$$
</td>
<td>
If <i><b>value</b></i> is <b>null</b> return <b>default</b>, otherwise <b>value</b> 
</td>
</tr>

<tr><td colspan="2"><h3>DateTime</h3></td></tr>

<tr>
<td>
addTime
(
$${\color{blue}string}$$ amount,
$${\color{blue}string}$$ date,
)
→ $${\color{blue}int}$$
</td>
<td>
Converts <i><b>date</b></i> to a <i>DateTime</i>, adds the <i><b>amount</b></i> expressed in plain language time values (ie: 500ms, 1 year, 3 weeks), and returns the date result as a <i>string</i>.
</td>
</tr>

<tr>
<td>
isBefore
(
$${\color{blue}dynamic}$$ date1,
$${\color{blue}dynamic}$$ date2,
)
→ $${\color{blue}int}$$
</td>
<td>
Converts <i><b>date1</b></i> and <i><b>date2</b></i> to <i>DateTime</i> and returns <b>true</b> if <i><b>date1</b></i> is earlier than <i><b>date2</b></i>.
</td>
</tr>

<tr>
<td>
isAfter
(
$${\color{blue}dynamic}$$ date1,
$${\color{blue}dynamic}$$ date2,
)
→ $${\color{blue}int}$$
</td>
<td>
Converts <i><b>date1</b></i> and <i><b>date2</b></i> to <i>DateTime</i> and returns <b>true</b> if <i><b>date1</b></i> is later than <i><b>date2</b></i>.
</td>
</tr>

<tr>
<td>
subtractTime
(
$${\color{blue}string}$$ amount,
$${\color{blue}string}$$ date,
)
→ $${\color{blue}int}$$
</td>
<td>
Converts <i><b>date</b></i> to a <i>DateTime</i>, subtracts the <i><b>amount</b></i> expressed in plain language time values (ie: 500ms, 1 year, 3 weeks), and returns the date result as a <i>string</i>.
</td>
</tr>

<tr>
<td>
timeBetween
(
$${\color{blue}string}$$ date1,
$${\color{blue}string}$$ date2,
)
→ $${\color{blue}int}$$
</td>
<td>
Converts <i><b>date1</b></i> and <i><b>date2</b></i> to <i>DateTime</i> and returns a <i>time between<i> expressed in plain language time values (ie: 500ms, 1 year, 3 weeks).
</td>
</tr>

<tr>
<td>
toDate
(
$${\color{blue}dynamic}$$ value, 
[
$${\color{blue}string}$$ inputFormat, 
$${\color{blue}string}$$ outputFormat
]
) 
→ $${\color{blue}string}$$ </td>
<td>
Converts <i><b>value</b></i> to <i>DateTime</i> using the specified <a href="https://api.flutter.dev/flutter/intl/DateFormat-class.html?gad_source=1&gclid=Cj0KCQiA88a5BhDPARIsAFj595gsWl6iGLAEwuUeYV4Gp104OLinjASa1hc4NqtQsVNETf9deCIINXIaAvgaEALw_wcB&gclsrc=aw.ds">inputFormat</a> and returns the result using the specified <a href="https://api.flutter.dev/flutter/intl/DateFormat-class.html?gad_source=1&gclid=Cj0KCQiA88a5BhDPARIsAFj595gsWl6iGLAEwuUeYV4Gp104OLinjASa1hc4NqtQsVNETf9deCIINXIaAvgaEALw_wcB&gclsrc=aw.ds">outputFormat</a>
</td>
</tr>

<tr>
<td>
toEpoch
(
$${\color{blue}dynamic}$$ value 
) 
→ $${\color{blue}int}$$ </td>
<td>
Converts <i><b>value</b></i> to <i>DateTime</i> and returns the number of <b>milliseconds</b> since 1970-01-01T00:00:00Z (UTC). Commonly referred to as <i>Unix</i> time.
</td>
</tr>


<tr><td colspan="2"><h3>Boolean</h3></td></tr>

<tr>
<td>
isBool
(
$${\color{blue}dynamic}$$ value
)
→ $${\color{blue}bool}$$</td>
<td>
If <i><b>value</b></i> is a <b>boolean</b> (true, false, 'true', 'false', '1', '0', 'yes', 'no') return <b>true</b>, otherwise <b>false</b>.
</td>
</tr>

<tr>
<td>
toBool
(
value
)
→ $${\color{blue}bool}$$ 
</td>
<td>
Converts <i><b>value</b></i> to <i>boolean</i>.  String values "true", "yes" and "1" return <b>true</b>, "false", "no" and "0" return <b>false</b>, othersie null.
</td>
</tr>


<tr><td colspan="2"><h3>Numeric</h3></td></tr>

<td>
abs
(
$${\color{blue}dynamic}$$ value
)
→ $${\color{blue}int}$$
</td>
<td>
Converts <i><b>value</b></i> to <i>numeric</i> and returns its absolute value 
</td>
</tr>

<tr>
<td>
acos
(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}double}$$
</td>
<td>
Converts <i><b>value</b></i> to <i>numeric</i> and returns its arc cosine 
</td>
</tr>

<tr>
<td>
asin
(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}double}$$
</td>
<td>
Converts <i><b>value</b></i> to <i>numeric</i> and returns its arc sine
</td>
</tr>

<tr>
<td>
atan
(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}double}$$
</td>
<td>
Converts <i><b>value</b></i> to <i>numeric</i> and returns its arc tangent 
</td>
</tr>


<tr>
<td>
ceil
(
$${\color{blue}dynamic}$$ value
)
→ $${\color{blue}int}$$
</td>
<td>
Converts <i><b>value</b></i> to <i>numeric</i> and returns the largest integer greater than or equal to the value. 
</td>
</tr>

<tr>
<td>
cos
(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}double}$$
</td>
<td>
Converts <i><b>value</b></i> to <i>numeric</i> and returns its cosine 
</td>
</tr>

<tr>
<td>
floor
(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}int}$$
</td>
<td>
Converts <i><b>value</b></i> to <i>numeric</i> and returns the largest integer less than or equal to the value. 
</td>
</tr>

<tr>
<td>
isNumeric
(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}bool}$$
</td>
<td>
If <i><b>value</b></i> is <b>numeric</b> return <b>true</b>, otherwise <b>false</b>. 
</td>
</tr>

<tr>
<td>
mod
(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}int}$$ divisor
) 
→ $${\color{blue}int}$$
</td>
<td>
Converts <i><b>value</b></i> to <i>numeric</i> and returns the remainder of the value divided by the *divisor* 
</td>
</tr>

<tr>
<td>
number
(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}bool}$$ currency, 
$${\color{blue}bool}$$ compact, 
[
$${\color{blue}bool}$$ semicompact
]
)  
→ $${\color{blue}string}$$ 
</td>
<td>
Converts <i><b>value</b></i> to <i>numeric</i>. 
<li>If <i><b>currency</b></i> is <b>true</b> it will add a dollar sign and keep 2 digits after the decimal</li>
<li>If <i><b>compact</b></i> is <b>true</b> it will suffux a number with a letter for example: k for thousand or M for million, creating a shortened</li> number representation
<li>If <i><b>semicompact</b></i> is <b>true</b> it will write the full word as the suffix, example: 1000 = 1 thousand</li>  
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
round
(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}int}$$ precision, 
$${\color{blue}bool}$$ pad
)  
→ $${\color{blue}int}$$
</td>
<td>
Converts <i><b>value</b></i> to <i>numeric</i> and returns  <i><b>value</b></i> rounded to the nearest digit before(-) or after (+) the decimal, and adds padding of trailing 0's. 
</td>
</tr>

<tr>
<td>
sin
(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}double}$$
</td>
<td>
Converts <i><b>value</b></i> to <i>numeric</i> and returns its sine 
</td>
</tr>

<tr>
<td>
tan
(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}double}$$
</td>
<td>
Converts <i><b>value</b></i> to <i>numeric</i> and returns its tangent
</td>
</tr>

<tr>
<td>
toDouble
(
$${\color{blue}dynamic}$$ value
)
→ $${\color{blue} int}$$ 
</td>
<td>
Converts <i><b>value</b></i> to a <i>double</i>
</td>
</tr>

<tr>
<td>
toInt
(
$${\color{blue}dynamic}$$ value
)
→ $${\color{blue} int}$$ 
</td>
<td>
Converts <i><b>value</b></i> to an <i>integer</i>
</td>
</tr>


<tr>
<td>
toNum
(
$${\color{blue}dynamic}$$ value
)
→ $${\color{blue}numeric}$$ 
</td>
<td>
Converts <i><b>value</b></i> to <i>numeric</i>
</td>
</tr>

<tr>
<td>
truncate
(
$${\color{blue}dynamic}$$ value, 
precision, 
pad
) 
→ $${\color{blue}double}$$ 
</td>
<td>
Truncates the value to the nearest digit before(-) or after (+) the decimal, and adds padding of trailing 0's. 
</td>
</tr>


<tr><td colspan="2"><h3>String</h3></td></tr>

<tr>
<td>
contains
(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}string}$$  pattern
)
→ $${\color{blue}bool}$$
</td>
<td>
Converts <i><b>value</b></i> to <i>string</i> and returns <b>true</b> if the result contains the <i><b>pattern</b></i>, otherwise <b>false</b>.
</td>
</tr>

<tr>
<td>
decode
(
$${\color{blue}string}$$ value
)
→ $${\color{blue}string}$$
</td>
<td>
Decodes <i><b>value</b></i> from BASE64 to UTF8
</td>
</tr>

<tr>
<td>
decrypt
(
$${\color{blue}string}$$ value,
$${\color{blue}string}$$ key
)
→ $${\color{blue}string}$$
</td>
<td>
Decrypts <i><b>value</b></i> using the supplied cyptopgraphy <i><b>key</b></i>
</td>
</tr>

<tr>
<td>
encode
(
$${\color{blue}string}$$ value
)
→ $${\color{blue}string}$$
</td>
<td>
Encodes <i><b>value</b></i> from UTF8 to BASE64
</td>
</tr>

<tr>
<td>
encrypt
(
$${\color{blue}string}$$ value,
$${\color{blue}string}$$ key
)
→ $${\color{blue}string}$$
</td>
<td>
Encrypts <i><b>value</b></i> using the supplied cyptopgraphy <i><b>key</b></i>
</td>
</tr>

<tr>
<td>
endsWith
(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}string}$$ pattern
)
→ $${\color{blue}bool}$$
</td>
<td>
Converts <i><b>value</b></i> to <i>string</i> and returns <b>true</b> if the result ends with the <i><b>pattern</b></i>, otherwise <b>false</b>.
</td>
</tr>

<tr>
<td id="hashfunction">
hash
(
$${\color{blue}dynamic}$$ value, 
[
$${\color{blue}string}$$ key
]
)
→ $${\color{blue}bool}$$
</td>
<td>
Converts <i><b>value</b></i> to <i>string</i> and returns the hashed value using the supplied hash <i><b>key</b></i>. If <i><b>key</b></i> is not supplied, the hask key from <a href="https://github.com/AppDaddy-Software-Solutions-Inc/framework-markup-language/wiki/Config">config.xml</a> is used.
</td>
</tr>

<tr>
<td>
join
(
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
Converts <i><b>value</b></i> to <i>string</i> and appends <i>value1</i> through <i>value9</i>
</td>
</tr>

<tr>
<td>
length
(
$${\color{blue}dynamic}$$ value
)
→ $${\color{blue}int}$$
</td>
<td>
If value is a <i><b>list</b></i> returns the number of entries in the list, otherwise converts <i><b>value</b></i> to <i>string</i> and returns its length  
</td>
</tr>

<tr>
<td>
lpad
(
$${\color{blue}dynamic}$$ value,
$${\color{blue}int}$$ length,
[
$${\color{blue}int}$$ character := " "
]
)
→ $${\color{blue}int}$$
</td>
<td>
Converts <i><b>value</b></i> to <i>string</i> and left pads it to the specified <i><b>length</b></i> using the specified <i><b>character</b>.
</td>
</tr>

<tr>
<td>
replace
(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}string}$$ pattern, 
$${\color{blue}string}$$ value2
) 
→ $${\color{blue}string}$$ 
</td>
<td>
Converts <i><b>value</b></i> to <i>string</i> and returns the result with all matching <i>pattern</i>'s replaced with <i><b>value2</b></i>
</td>
</tr>

<tr>
<td>
rpad
(
$${\color{blue}dynamic}$$ value,
$${\color{blue}int}$$ length,
[
$${\color{blue}int}$$ character := " "
]
)
→ $${\color{blue}int}$$
</td>
<td>
Converts <i><b>value</b></i> to <i>string</i> and right pads it to the specified <i><b>length</b></i> using the specified <i><b>character</b>.
</td>
</tr>


<tr>
<td>
split(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}string}$$ character, 
[
$${\color{blue}int}$$ index
]
)
→ $${\color{blue}dynamic}$$</td>
<td>
Converts <i><b>value</b></i> to <i>string</i>, splits the result using the specified <i><b>character</b></i>. If <i><b>index</b></i> is not null, returns the value at the specified position in the resulting list, otherwise returns the list.
</td>
</tr>

<tr>
<td>
startsWith
(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}string}$$ pattern
) 
→ $${\color{blue}bool}$$ 
</td>
<td>
Converts <i><b>value</b></i> to <i>string</i> and returns <b>true</b> if the result starts with the <i><b>pattern</b></i>, otherwise <b>false</b>.
</td>
</tr>

<tr>
<td>
substring
(
$${\color{blue}dynamic}$$ value, 
$${\color{blue}int}$$ fromIndex, 
$${\color{blue}int}$$ toIndex
) 
→ $${\color{blue}string}$$ 
</td>
<td>
Converts <i><b>value</b></i> to <i>string</i> and returns the trimmed substring from index <i><b>fromIndex</b></i> to <i><b>toIndex</b></i>. If <i><b>toIndex</b></i> is not suppied, it is assumed to be to the end of the the string.   
</td>
</tr>

<tr>
<td>
toHex
(
$${\color{blue}dynamic}$$ value,
[
$${\color{blue}bool}$$ add0xprefix := false
]
) 
→ $${\color{blue}string}$$ 
</td>
<td>
Converts <i><b>value</b></i> to <i>int</i> and then to its base16 hexidecimal equivalent. If <i><b>add0xprefix</b></i> is <b>true</b> the result is prefixed with '0x'. The result is returned as a <b>string</b>
</td>
</tr>

<tr>
<td>
toJson
(
$${\color{blue}dynamic}$$ value
)  
→ $${\color{blue}string}$$ 
</td>
<td>
Converts <i><b>value</b></i> to <i>string</i> and parses the result as json. If valid, the formatted result is returned, otherwise null.
</td>
</tr>

<tr>
<td>
toLower
(
$${\color{blue}dynamic}$$ value
)  
→ $${\color{blue}string}$$ 
</td>
<td>
Converts <i><b>value</b></i> to <i>string</i> and returns the string with all characters converted to lower case.
</td>
</tr>

<tr>
<td>
toStr
(
$${\color{blue}dynamic}$$ value
) 
→ $${\color{blue}string}$$ 
</td>
<td>
Converts <i><b>value</b></i> to <i>string</i>
</td>
</tr>

<tr>
<td>
toUpper
(
$${\color{blue}dynamic}$$ value
)  
→ $${\color{blue}string}$$ 
</td>
<td>
Converts <i><b>value</b></i> to <i>string</i> and returns the string with all characters converted to upper case.
</td>
</tr>

<tr>
<td>
toXml
(
$${\color{blue}dynamic}$$ value
)  
→ $${\color{blue}string}$$ 
</td>
<td>
Converts <i><b>value</b></i> to <i>string</i> and parses the result as xml. If valid, the formatted result is returned, otherwise null.
</td>
</tr>


<tr><td colspan="2"><h3>List</h3></td></tr>

<tr>
<td>
elementAt
(
$${\color{blue}list}$$ list, 
$${\color{blue}int}$$ index
)  
→ $${\color{blue}dynamic}$$ 
</td>
<td>
Returns the element in the <i><b>list</b></i> at the specified at <i><b>index</b></i>
</td>
</tr>

<tr>
<td>
indexOf
(
$${\color{blue}list}$$ object, 
$${\color{blue}int}$$ list
)  
→ $${\color{blue}int}$$ 
</td>
<td>
Returns the <i><b>index</b></i> in the <i><b>list</b></i> of the specified <i><b>object</b></i>. Null if not in the list.
</td>
</tr>

<tr>
<td>
toList
(
$${\color{blue}list}$$ list, 
[
$${\color{blue}string}$$ where
]
)  
→ $${\color{blue}list}$$ 
</td>
<td>
Returns the elements in the <i><b>list</b></i> matching the <i><b>where</b></i> clause. <br><br>Note: The <i><b>where</b></i> clause need's to be passed as a literal (un-translated) string. This can be achieved using a <a href="./Blob">&lt;BLOB/></a> variable in place of the actual <i><b>where</b></i> and instead paasing a binding to the variable in its place.
</td>
</tr>

<tr>
<td>
first
(
$${\color{blue}list}$$ list, 
[
$${\color{blue}string}$$ where
]
)  
→ $${\color{blue}list}$$ 
</td>
<td>
Returns the first element in the <i><b>list</b></i> matching the <i><b>where</b></i> clause. <br><br>Note: The <i><b>where</b></i> clause need's to be passed as a literal (un-translated) string. This can be achieved using a <a href="./Blob">&lt;BLOB/></a> variable in place of the actual <i><b>where</b></i> and instead paasing a binding to the variable in its place.
</td>
</tr>

<tr>
<td>
last
(
$${\color{blue}list}$$ list, 
[
$${\color{blue}string}$$ where
]
)  
→ $${\color{blue}list}$$ 
</td>
<td>
Returns the last element in the <i><b>list</b></i> matching the <i><b>where</b></i> clause. <br><br>Note: The <i><b>where</b></i> clause need's to be passed as a literal (un-translated) string. This can be achieved using a <a href="./Blob">&lt;BLOB/></a> variable in place of the actual <i><b>where</b></i> and instead paasing a binding to the variable in its place.
</td>
</tr>

<tr>
<td>
sum
(
$${\color{blue}list}$$ list, 
$${\color{blue}string}$$ field,
[
$${\color{blue}string}$$ where
]
)  
→ $${\color{blue}double}$$ 
</td>
<td>
Returns the sum of all elements in the <i><b>list</b></i> for the specified <i><b>field</b></i> matching the <i><b>where</b></i> clause. <br><br>Note: The <i><b>where</b></i> clause need's to be passed as a literal (un-translated) string. This can be achieved using a <a href="./Blob">&lt;BLOB/></a> variable in place of the actual <i><b>where</b></i> and instead paasing a binding to the variable in its place.
</td>
</tr>

<tr>
<td>
average/avg
(
$${\color{blue}list}$$ list, 
$${\color{blue}string}$$ field,
[
$${\color{blue}string}$$ where
]
)  
→ $${\color{blue}double}$$ 
</td>
<td>
Returns the average of all elements in the <i><b>list</b></i> for the specified <i><b>field</b></i> matching the <i><b>where</b></i> clause. <br><br>Note: The <i><b>where</b></i> clause need's to be passed as a literal (un-translated) string. This can be achieved using a <a href="./Blob">&lt;BLOB/></a> variable in place of the actual <i><b>where</b></i> and instead paasing a binding to the variable in its place.
</td>
</tr>

<tr>
<td>
count/cnt
(
$${\color{blue}list}$$ list, 
$${\color{blue}string}$$ field,
[
$${\color{blue}string}$$ where
]
)  
→ $${\color{blue}int}$$ 
</td>
<td>
Returns the count of all elements in the <i><b>list</b></i> for the specified <i><b>field</b></i> matching the <i><b>where</b></i> clause. <br><br>Note: The <i><b>where</b></i> clause need's to be passed as a literal (un-translated) string. This can be achieved using a <a href="./Blob">&lt;BLOB/></a> variable in place of the actual <i><b>where</b></i> and instead paasing a binding to the variable in its place.
</td>
</tr>

<tr>
<td>
minimum/min
(
$${\color{blue}list}$$ list, 
$${\color{blue}string}$$ field,
$${\color{blue}string}$$ where
)  
→ $${\color{blue}double}$$ 
</td>
<td>
Returns the minimum of all elements in the <i><b>list</b></i> for the specified <i><b>field</b></i> matching the <i><b>where</b></i> clause. <br><br>Note: The <i><b>where</b></i> clause need's to be passed as a literal (un-translated) string. This can be achieved using a <a href="./Blob">&lt;BLOB/></a> variable in place of the actual <i><b>where</b></i> and instead paasing a binding to the variable in its place.
</td>
</tr>

<tr>
<td>
maximum/max
(
$${\color{blue}list}$$ list, 
$${\color{blue}string}$$ field,
$${\color{blue}string}$$ where
)  
→ $${\color{blue}double}$$ 
</td>
<td>
Returns the maximum of all elements in the <i><b>list</b></i> for the specified <i><b>field</b></i> matching the <i><b>where</b></i> clause. <br><br>Note: The <i><b>where</b></i> clause need's to be passed as a literal (un-translated) string. This can be achieved using a <a href="./Blob">&lt;BLOB/></a> variable in place of the actual <i><b>where</b></i> and instead paasing a binding to the variable in its place.
</td>
</tr>

<tr>
<td>
read
(
$${\color{blue}list}$$ list, 
$${\color{blue}string}$$ field
)  
→ $${\color{blue}dynamic}$$ 
</td>
<td>
Reads the value of the first element in the <i><b>list</b></i> for the specified <i><b>field</b></i>.
</td>
</tr>

<tr>
<td>
write
(
$${\color{blue}list}$$ list, 
$${\color{blue}string}$$ field
$${\color{blue}string}$$ value
)  
→ $${\color{blue}dynamic}$$ 
</td>
<td>
Writes the value to the first element in the <i><b>list</b></i> for the specified <i><b>field</b></i>.<br><br>Note: This does not automatically cause the <a href="./DataBroker">databroker</a> to notify its listeners. To do this use the databroker's <i><b>notify()</b></i> method.
</td>
</tr>

<tr><td colspan="2"><h3>GeoSpacial</h3></td></tr>

<tr>
<td>
distance
(
$${\color{blue}string}$$ latitude1, 
$${\color{blue}string}$$ longitude1, 
$${\color{blue}string}$$ latitude2, 
$${\color{blue}string}$$ longitude2, 
)  
→ $${\color{blue}meters}$$ 
</td>
<td>
Calculates the disance in between point(<i><b>latitude1</b></i>,<i><b>longitude1</b></i>) and point(<i><b>latitude2</b></i>,<i><b>longitude2</b></i>)
</td>
</tr>


<tr><td colspan="2"><h3>Other</h3></td></tr>

<tr>
<td>
$${\color{blue}pkg.method}$$ 
(
[
$${\color{blue}dynamic}$$ parameter1, 
$${\color{blue}dynamic}$$ parameter2, 
...
, 
$${\color{blue}dynamic}$$ parameterN, 
]
)  
</td>
<td>
Calls the plugin method `<method>` in [`<PACKAGE id="<pkg>"/>`](./Package) and returns the dynamic result. 
</td>
</tr>

</table>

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
- [Scope](./Scope)
- [Data Binding](./DataBinding)
- [Widgets](./Widget)
- [Events](./Events)

