Reverses the order of the elements in an array.  
_Available in release 0.11.0_

## Syntax
**JSArray.Reverse** _a_

## Parameters
* The _a_ parameter contains the native JavaScript array on which the operation will be performed.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim numbers As Object
numbers = JSArray.Create("one", "two", "three")

JSArray.Reverse numbers
Print numbers
```
### Output
```
three,two,one
```

## See Also
[JSArray.Create](JSArray.Create)     
[JavaScript - Array.reverse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reverse)