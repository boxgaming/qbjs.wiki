Removes whitespace from the beginning of this string and returns a new string, without modifying the original string.

## Syntax
_result$_ = **String.TrimStart** (_s$_)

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
[String.TrimEnd](String.TrimEnd)  
[Javascript - String.trimEnd()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/trimStart)