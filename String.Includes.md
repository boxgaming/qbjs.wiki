Performs a case-sensitive search to determine whether a given string may be found within this string, returning true (-1) or false (0) as appropriate.

## Syntax
_result_ = **String.Includes** (_s$_, _searchStr$_)

## Parameters
* The _s$_ parameter contains the string to search.
* The _searchString$_ parameter contains the string to search for within _s$_.

## Example
```qbasic
Import String From "lib/lang/string.bas"

Dim s As String
s = "The quick brown fox jumped over the lazy dog."

Print "Includes 'fox'    "; String.Includes(s, "fox")
Print "Includes 'wolf'   "; String.Includes(s, "wolf")
```
### Output
```
Includes 'fox'    -1
Includes 'wolf'   0
```

## See Also
[String.StartsWith](String.StartsWith)  
[String.EndsWith](String.EndsWith)  
[Javascript - String.includes()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/includes)