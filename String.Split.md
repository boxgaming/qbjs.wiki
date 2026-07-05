Takes a pattern and divides this string into an ordered list of substrings by searching for the pattern, puts these substrings into an array, and returns the array.

## Syntax
**String.Split** _s$_, _delimiter$_, _results$()_ [, _regex%_]  
    
_results$()_ = **String.Split** ( _s$_, _delimiter$_ [, _regex%_] )  

## Parameters
* The _s$_ parameter contains the string to split.
* The _searchStr$_ indicates the search pattern for the delimiter that will be used to split the string.
* The _results$()_ parameter is a string array that will contain the results of the split.
* If true (non-zero) the optional _regex&_ parameter indicates that the _delimiter$_ parameter should be evaluated as a [regular expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions). By default, it will be treated as a plain string.

## Example
```basic
Import String From "lib/lang/string.bas"

ReDim result(0) As String
String.Split "one|two|three", "|", result()
PrintResults result()

String.Split "red  " + Chr$(10) + "green       blue orange", "\s+", result(), -1
PrintResults result()

Sub PrintResults (result() As String)
    Print "-------------["; UBound(result); "]----------------"
    For i=1 To UBound(result)
        Print result(i)
    Next i
End Sub
```
### Output
```
-------------[3]----------------
one
two
three
-------------[4]----------------
red
green
blue
orange
```
## See Also
[String.Match](String.Match)  
[Javascript - String.split()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split)