Removes one or more elements from an array at a specified index location.  
_Available in release 0.11.0_

## Syntax
**JSArray.Remove** _a_, _start%_ [, _deleteCount%_]

## Parameters
* The _a_ parameter contains the native JavaScript array on which the operation will be performed.
* The _start%_ parameter indicates the zero-based index at which to start changing the array.
* The _deleteCount%_ parameter indicates the number of elements in the array to remove from _start_.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim numbers As Object
numbers = JSArray.Create(1, 2, 3, 5, 4, 7, 7, 5)

JSArray.Remove numbers, 3
Print JSArray.Join(numbers)

JSArray.Remove numbers, 4, 2
Print JSArray.Join(numbers)
```
### Output
```
1,2,3,4,7,7,5
1,2,3,4,5
```

## See Also
[JSArray.Create](JSArray.Create)  
[JSArray.Insert](JSArray.Insert)  
[JSArray.Join](JSArray.Join)  
[JSArray.Slice](JSArray.Slice)  
[JSArray.Splice](JSArray.Splice)