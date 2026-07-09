Sorts the elements of an array.  
_Available in release 0.11.0_

## Syntax
**JSArray.Sort** _a_ [, _compareFn_]

## Parameters
* The _a_ parameter contains the native Javascript array on which the operation will be performed.
* The optional _compareFn_ parameter is a reference to a function that determines the order of the elements. The function is called with the following arguments:
  * _a_  
    The first element for comparison. Will never be undefined.
  * _b_  
    The second element for comparison. Will never be undefined.

  It should return a number where:  
  * A negative value indicates that a should come before b.
  * A positive value indicates that a should come after b.
  * Zero or NaN indicates that a and b are considered equal.

  If omitted, the array elements are converted to strings, then sorted according to each character's Unicode code point value.

## Example 1 - Default sort function
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim colors As Object
colors = JSArray.Create("red", "green", "blue", "orange", "yellow")

JSArray.Sort colors
Print colors
```
### Output
```
blue,green,orange,red,yellow
```

## Example 2 - User-defined sort functions
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim numbers As Object
numbers = JSArray.Create(5, 27, 18, 9, 4, 22, 20)

JSArray.Sort numbers, @SortAsc
Print JSArray.Join(numbers)

JSArray.Sort numbers, @SortDesc
Print JSArray.Join(numbers)


Function SortAsc (a, b)
    SortAsc = a - b
End Function

Function SortDesc (a, b)
    SortDesc = b - a
End Function
```
### Output
```
4,5,9,18,20,22,27
27,22,20,18,9,5,4
```

## See Also
[JSArray.Create](JSArray.Create)  
[JSArray.Reduce](JSArray.Reduce)  
[Javascript - Array.sort()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)