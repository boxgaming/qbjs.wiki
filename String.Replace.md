Returns a new string with all matches of a pattern replaced by a replacement. The pattern can be a string or a [regular expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions).

## Syntax
_result$_ = **String.Replace** (_s$_, _searchStr$_, _replaceStr$_ [, _regex%_])

## Parameters
* The _s$_ parameter contains the source string.
* The _searchStr$_ indicates the search pattern used to locate the values to replace in the given string _s$_.
* The _replaceStr$_ parameter contains the replacement value.
* If true (non-zero) the optional _regex%_ parameter indicates that the _searchStr$_ parameter should be evaluated as a [regular expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions). By default, it will be treated as a plain string.

## Example
```basic
Import String From "lib/lang/string.bas"

Dim s As String
s = "The quick brown fox jumped over the lazy dog. It barked."

s2 = String.Replace(s, "fox", "wolf")
s2 = String.Replace(s2, "dog", "coyote")
Print s2

s2 = String.Replace(s, "fox|dog", "animal", -1)
Print s2
```
### Output
```
The quick brown wolf jumped over the lazy coyote. It barked.
The quick brown animal jumped over the lazy animal. It barked.
```

## See Also
[Javascript - String.replaceAll()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replaceAll)