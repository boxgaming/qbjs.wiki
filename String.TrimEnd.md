Removes whitespace from the end of this string and returns a new string, without modifying the original string.

## Syntax
_result$_ = **String.TrimEnd** (_s$_)

## Parameters
* The _s$_ parameter contains the string to trim.

## Example
```basic
Import String From "lib/lang/string.bas"

Print String.TrimStart("    Why was this padded?   "); "|"
Print String.TrimEnd("    Only trim the end     "); "|"
```
### Output
```
Why was this padded?   |
    Only trim the end|
```

## See Also
[String.TrimStart](String.TrimStart)  
[Javascript - String.trimEnd()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/trimEnd)