Returns the first index at which a given element can be found in the array, or -1 if it is not present.  
_Available in release 0.11.0_

## Syntax
_result%_ = **JSArray.IndexOf** ( _a_, _searchElement_ [,_fromIndex%_] )

## Parameters
* The _a_ parameter contains the native Javascript array on which the operation will be performed.
* The _searchElement_ parameter contains the value used for comparison.
* The optional _fromIndex%_ specifies the 0-based index of the item to retrieve from the array. Negative integers count back from the last item in the array.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim colors As Object
colors = JSArray.Create("red", "green", "blue", "orange", "yellow", "white")

Print JSArray.IndexOf(colors, "blue")
Print JSArray.IndexOf(colors, "red")
```
### Output
```
2
0
```

## See Also
[JSArray.Create](JSArray.Create)  
[JSArray.LastIndexOf](JSArray.LastIndexOf)  
[Javascript - Array.indexOf()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf)