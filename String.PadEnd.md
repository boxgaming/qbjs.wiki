Pads a string with a given string (repeated and/or truncated, if needed) so that the resulting string has a given length. The padding is applied from the end of this string.

## Syntax
_result$_ = **String.PadEnd** (_s$_, _targetLength%_ [,__padStr%_])

## Parameters
* The _s$_ parameter contains the string to pad.
* _targetLength%_ specifies the length of the resulting string once the current str has been padded.
* The optional _padStr$_ parameter contains the string to pad the current _s$_ with. If _padStr$_ is too long to stay within _targetLength%_, it will be truncated from the end. The default value is the space character.

## Example
```qbasic
Import String From "lib/lang/string.bas"

Print String.PadEnd("monkeys", 25, ".")
Print String.PadEnd("kangaroos", 25, ".")
Print String.PadEnd("alligators", 25, ".")
```
### Output
```
monkeys..................
kangaroos................
alligators...............
```

## See Also
[String.PadStart](String.PadStart)  
[Javascript - String.padEnd()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/padEnd)