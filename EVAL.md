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
| Name            | Return Type   | Description | 
|-----------------|---------------|-------------|
| <h3>Logical</h3> |
| case(binding value, case1, return1, case2, return2, case3, return3, case4, return4, case5, return5, case6, return6, case7, return7, case8, return8, case9, return9, case10, return10)    | string  |  Attempts to match the binding value to a case value and returns a value from that case |
| contains(value, string pattern)    | string, String   | Returns true if the value contains the string pattern. |
| endsWith(value, string pattern)    | string, String   | Returns true if the value ends with the string pattern. |
| if(value, valueTrue, valueFalse)  | any | Returns value ? valueTrue : valueFalse |
| isBool/isboolean(value)  | any | Returns true if the value is true/false. |
| isNull(value)  | any | Returns true if the value is null. |
| noe(val)    | string  | Null or Empty. true if the value is null or empty. |
| nvl(value, defaultvalue) | any | If value is null replace value with defaultvalue. |
| isNumeric(value)  | any  |  Returns true if the value is numeric. |
| <h3>Math</h3> |
| abs($${\color{blue}dynamic}$$ value)    | int     | Converts **value** to *numeric* and returns its absolute value |
| ceil($${\color{blue}dynamic}$$ value)   | int     | Converts **value** to *numeric* and returns the largest integer greater than or equal to the value. |
| cos($${\color{blue}dynamic}$$ value)    | double  | Converts **value** to *numeric* and returns its cosine |
| floor($${\color{blue}dynamic}$$ value)  | int     | Converts **value** to *numeric* and returns the largest integer less than or equal to the value. |
| pi                      | double  | The value pi. |
| round($${\color{blue}dynamic}$$ value, $${\color{blue}int}$$ precision, $${\color{blue}bool}$$ pad)  | double | Converts **value** to *numeric* and returns value rounded to the nearest digit before(-) or after (+) the decimal, and adds padding of trailing 0's. |
| mod($${\color{blue}dynamic}$$ value, $${\color{blue}int}$$ divisor) | double | Converts **value** to *numeric* and returns the remainder of the value divided by the *divisor* |
| <h3>String</h3>
| join($${\color{blue}dynamic}$$ value, $${\color{blue}dynamic}$$ value1, $${\color{blue}dynamic}$$ value2, ... , $${\color{blue}dynamic}$$ value9)  | String | Converts **value** to *string* and appends *value1* through *value9* converted to *string* |
| length($${\color{blue}dynamic}$$ value) → $${\color{blue}dynamic}$$ int | int | Measures the length of the passed value.  If value is a *list* it returns the length of the list. If value is a $${\color{blue}dynamic}$$ returns the length of the string, otherwise returns length of **value** converted to *string*  |
| split($${\color{blue}dynamic}$$ value, $${\color{blue}string}$$ character, $${\color{blue}int}$$ index)  | string | Converts **value** to *string* and returns the index of the string after splitting by character pattern. |
| startsWith($${\color{blue}dynamic}$$ value, $${\color{blue}string}$$ pattern)    | string, String   | Returns true if the value starts with the string pattern. |
| substring($${\color{blue}dynamic}$$ value, $${\color{blue}int}$$ fromIndex, $${\color{blue}dynamic}$$ toIndex)  | string | Trims the string to the specified index. Includes the start index excludes the stop index. |
| replace($${\color{blue}dynamic}$$ value, $${\color{blue}string}$$ pattern, $${\color{blue}string}$$ replacewith) | string | Replace all pattern matched value within a string value with a replace value |
| <h3>Conversion & Formatting</h3>
| number(value, currency, compact, semicompact)  | double, bool, bool, optional bool | Outputs double numbers as formatted strings, such as adding the dollar ($) in front for currency, adding commas between the thousandths or compacting 1000000 down to 1M or semi compacting it to 1 million.  |
| toBoolean(value)  | string | Can take `no`, `yes`, `0`, `1` and convert it to `false` or `true`. |
| toDate(value, input format, output format) | date(string/int) | Converts a datetime format ie: toDate('2023-1-1T16:20:59.001', 'YYYY-MM-dd HH:mm:ss', 'YYYY-MM-dd HH:mm:ss') returns '2023/01/01 16:20:59' | 
| toLower(value)  | string  | Converts the value to lowercase. |
| toNumber(value) / tonum(value) | Num | Change a string value to a number |
| toString(value) / tostr(value) | String | Change a value to a string |
| toUpper(value)  | string |   Converts the value to uppercase. |
| truncate(value, precision, pad)      | double, int, bool | Truncates the value to the nearest digit before(-) or after (+) the decimal, and adds padding of trailing 0's. |
| `<pkg>.<method>(p1, p2, ... pn)`  | dynamic | Calls the plugin method `<method>` in [`<PACKAGE id="<pkg>"/>`](./Package) and returns the dynamic result.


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

