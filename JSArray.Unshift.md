Adds the specified elements to the beginning of an array.  
_Available in release 0.11.0_

## Syntax
**JSArray.Unshift** _a_, _item1_ [, _item2_, ... _itemN_]

## Parameters
* The _a_ parameter contains the native Javascript array on which the operation will be performed.
* One or more _item_ parameters can be passed to the method.  Items will be added to the beginning of the array in the order they appear in the list.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim numbers As Object
numbers = JSArray.Create("one", "two")

JSArray.Unshift numbers, "three"
Print JSArray.Length(numbers)
Print JSArray.Join(numbers)

JSArray.Unshift numbers, "four", "five", "six"
Print JSArray.Length(numbers)
Print JSArray.Join(numbers)
```
### Output
```
3
three,one,two
6
four,five,six,three,one,two
```

## See Also
[JSArray.Create](JSArray.Create)  
[JSArray.Join](JSArray.Join)  
[JSArray.Length](JSArray.Length)  
[JSArray.Push](JSArray.Push)  
[JSArray.Shift](JSArray.Shift)  
[Javascript - Array.unshift()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/unshift)