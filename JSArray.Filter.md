Returns false if it finds an element in the array that does not satisfy the provided testing function. Otherwise, it returns true.  
_Available in release 0.11.0_

## Syntax
_filteredArray_ = **JSArray.Filter** ( _a_, _callbackFn_ )

## Parameters
* The _a_ parameter contains the native Javascript array on which the operation will be performed.
* The _callbackFn_ parameter specifies a function to execute for each element in the array. It should return a true value to indicate the element passes the test, and a false value otherwise. The function is called with the following arguments:
  * _element_  
    The current element being processed in the array.
  * _index_  
    The index of the current element being processed in the array.
  * _array_  
    The array every() was called upon.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim numbers As Object
numbers = JSArray.Create(5, 27, 18, 9, 4, 22, 20)

Dim filtered As Object
filtered = JSArray.Filter(numbers, @RangeFilter)

Print filtered

Function RangeFilter (element)
    RangeFilter = element >= 15 And element <= 25
End Function
```
### Output
```
18,22,20
```

## See Also
[JSArray.Create](JSArray.Create)    
[Javascript - Array.filter()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)