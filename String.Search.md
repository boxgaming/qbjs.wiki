Executes a search for a match between a [regular expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions) and this string, returning the index of the first match in the string, or 0 if no match was found.

## Syntax
_result_ = **String.Search** (_s$_, _regex$_)

## Parameters
* The _s$_ parameter contains the string to search.
* The _regex$_ parameter contains the regular expression used to search within _s$_.

## Example
```basic
Import String From "lib/lang/string.bas"

Dim s As String
s = "The quick brown fox jumped over the lazy dog."

Print String.Search(s, "[^\w\s']"); 'Anything not a word character, whitespace or apostrophe
Print " "; Mid$(s, String.Search(s, "[^\w\s']"))
```
### Output
```
 45  .
```
## See Also
[String.Match](String.Match)  
[Javascript - String.search()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/search)