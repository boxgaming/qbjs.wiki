Pads a string with a given string (repeated and/or truncated, if needed) so that the resulting string has a given length. The padding is applied from the start of this string.

## Syntax
_result$_ = **String.PadStart** (_s$_, _targetLength%_ [,__padStr%_])

## Parameters
* The _s$_ parameter contains the string to pad.
* _targetLength%_ specifies the length of the resulting string once the current str has been padded.
* The optional _padStr$_ parameter contains the string to pad the current _s$_ with. If _padStr$_ is too long to stay within _targetLength%_, it will be truncated from the end. The default value is the space character.

## Example
```basic
Import String From "lib/lang/string.bas"

Print String.PadStart("9302", 8, "0")
```
### Output
```
00009302
```

## See Also
[String.PadEnd](String.PadEnd)  
[Javascript - String.padStart()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/padStart)