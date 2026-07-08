Changes the contents of an array by removing or replacing existing elements and/or adding new elements in place.  
_Available in release 0.11.0_

## Syntax
**JSArray.Splice** _a_, _start%_ [, _deleteCount%_, _item1_, _item2_ ..., _itemN_]

## Parameters
* The _a_ parameter contains the native JavaScript array on which the operation will be performed.
* The _start%_ parameter indicates the zero-based index at which to start changing the array.
* The optional _deleteCount%_ parameter indicates the number of elements in the array to remove from _start_.  If not specified, all elements of the array will be removed.
* Optionally, one or more _item_ parameters can be passed to the method.  Items will be inserted into the array in the order they appear in the list at the position indicated by _start_.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim months As Object
months = JSArray.Create("Jan", "Mar", "Apr", "Jul", "Jun")

JSArray.Splice months, 1, 0, "Feb"
Print JSArray.Join(months)

JSArray.Splice months, 4, 1, "May"
Print JSArray.Join(months)
```
### Output
```
Jan,Feb,Mar,Apr,Jul,Jun
Jan,Feb,Mar,Apr,May,Jun
```

## See Also
[JSArray.Create](JSArray.Create)    
[JSArray.Join](JSArray.Join)  
[JSArray.Slice](JSArray.Slice)  
[JSArray.Splice](JSArray.Splice)  
[JavaScript - Array.splice()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)