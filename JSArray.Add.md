Adds the specified elements to the end of an array.  
_This method is functionally identical to the [Push](JSArray.Push) method._  
_Available in release 0.11.0_

## Syntax
**JSArray.Add** _a_, _item1_ [, _item2_, ... _itemN_]

## Parameters
* The _a_ parameter contains the native Javascript array on which the operation will be performed.
* One or more _item_ parameters can be passed to the method.  Items will be added to the end of the array in the order they appear in the list.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim numbers As Object
numbers = JSArray.Create("one", "two")

JSArray.Add numbers, "three"
Print JSArray.Length(numbers)
Print JSArray.Join(numbers)

JSArray.Add numbers, "four", "five", "six"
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
[JSArray.Create](JSArray.Create)  
[JSArray.Join](JSArray.Join)  
[JSArray.Length](JSArray.Length)  
[JSArray.Push](JSArray.Push)  