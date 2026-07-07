Adds the specified elements to the end of an array.  
_Available in release 0.11.0_

## Syntax
**JSArray.Push** _a_, _item1_ [, _item2_, ... _itemN_]

## Parameters
* The _a_ parameter contains the native Javascript array on which the operation will be performed.
* One or more _item_ parameters can be passed to the method.  Items will be added to the end of the array in the order they appear in the list.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim numbers As Object
numbers = JSArray.Create("one", "two")

JSArray.Push numbers, "three"
Print JSArray.Length(numbers)
Print JSArray.Join(numbers)

JSArray.Push numbers, "four", "five", "six"
Print JSArray.Length(numbers)
Print JSArray.Join(numbers)
```
### Output
```
3
one,two,three
6
one,two,three,four,five,six
```

## See Also
[JSArray.Add](JSArray.Add)  
[JSArray.Create](JSArray.Create)  
[JSArray.Join](JSArray.Join)  
[JSArray.Length](JSArray.Length)  
[Javascript - Array.push()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push)