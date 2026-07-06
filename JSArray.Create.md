Creates a new array. If no parameters are specified a new, empty array will be created.  
_Available in release 0.11.0_

## Syntax
_a_ = **JSArray.Create** ([_item1_, _item2_, ... _itemN_])

## Parameters
* The optional _item_ parameters can be used to prepopulate the array. Valid items parameters can be strings, numbers, objects, QBasic arrays or other native Javascript arrays.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim colors As Object
colors = JSArray.Create("red", "green", "blue", "orange", "yellow", "white")

Print JSArray.Length(colors)
Print JSArray.Item(colors, 0)

Dim moreColors As Object
moreColors = JSArray.Create(colors, "black", "purple")

Print JSArray.Length(moreColors)
Print JSArray.At(moreColors, -1)
```
### Output
```
6
8
purple
```

## See Also
[JSArray.At](JSArray.At)  
[JSArray.Concat](JSArray.Concat)  
[JSArray.Item](JSArray.Item)  
[JSArray.Length](JSArray.Length)  