Returns the last index at which a given element can be found in the array, or -1 if it is not present. The array is searched backwards, starting at fromIndex. 
_Available in release 0.11.0_

## Syntax
_result%_ = **JSArray.LastIndexOf** ( _a_, _searchElement_ [,_fromIndex%_] )

## Parameters
* The _a_ parameter contains the native Javascript array on which the operation will be performed.
* The _searchElement_ parameter contains the value used for comparison.
* The optional _fromIndex%_ specifies the 0-based index at which to begin the search.  If not specified, the search will start at the end of the array.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim numbers As Object
numbers = JSArray.Create(5, 7, 3, 4, 2, 5, 1, 6)

Print JSArray.LastIndexOf(numbers, 5)
Print JSArray.LastIndexOf(numbers, 5, 3)
```
### Output
```
5
0
```

## See Also
[JSArray.Create](JSArray.Create)  
[JSArray.IndexOf](JSArray.IndexOf)  
[Javascript - Array.indexOf()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf)