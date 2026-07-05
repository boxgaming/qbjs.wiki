Retrieves the result of matching this string against a [regular expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions). Results are returned as an array of strings.

## Syntax
**String.Match** _s$_, _regex$_, _results$()_ [, _g_]  
  
_results$()_ = **String.Match** ( _s$_, _regex$_ [, _g_] )

## Parameters
* The _s$_ parameter contains the string to split.
* The _regex$_ parameter contains the regular expression that will be used to search the given string in _s$_.
* The _results$()_ parameter is a string array that will contain the results of the match.
* The optional group identifier parameter, _g_, can be used when the regular expression contains a group pattern.  This can either be the group number or group name.

## Example
```qbasic
Import String From "lib/lang/string.bas"

Dim s As String
s = "The quick brown fox jumped over the lazy dog. It barked."
String.Match s, "(fox|dog|wolf)", result()
PrintResults result()
String.Match s, "[A-Z]", result()
PrintResults result()

' reference match results by group number
s = "<list><item>value one</item><item>value two</item></list>"
String.Match s, "<item>([^<]+)<\/item>", results(), 1
PrintResults results()

' reference match results by group name
String.Match s, "<item>(?<itemvalue>[^<]+)<\/item>", results(), "itemvalue"
PrintResults results()

Sub PrintResults (result() As String)
    Print "-------------["; UBound(result); "]----------------"
    For i=1 To UBound(result)
        Print result(i)
    Next i
End Sub
```
### Output
```
-------------[2]----------------
fox
dog
-------------[2]----------------
T
I
-------------[2]----------------
value one
value two
-------------[2]----------------
value one
value two
```
## See Also
[String.Split](String.Split)  
[Javascript - String.match()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/match)