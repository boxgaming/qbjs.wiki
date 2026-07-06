Concatenates one or more variables and/or arrays into a new array.  
_Available in release 0.11.0_

## Syntax
_newArray_ = **JSArray.Concat** (_a_, _item1_ [, _item2_, ... _itemN_])

## Parameters
* The _a_ parameter contains the native Javascript array on which the operation will be performed.
* Valid _item_ parameters can be strings, numbers, objects, QBasic arrays or other native Javascript arrays.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim colors As Object
colors = JSArray.Create("red", "green", "blue", "orange", "yellow", "white")

Dim otherColors(2) As String
otherColors(1) = "black"
otherColors(2) = "purple"

Dim allColors As Object
allColors = JSArray.Concat(colors, otherColors, "pink", "brown")

Print JSArray.Length(allColors)
Print JSArray.Item(allColors, 6)
Print JSArray.Item(allColors, 8)
```
### Output
```
10
black
pink
```

## See Also
[JSArray.Create](JSArray.Create)  
[JSArray.Item](JSArray.Item)  
[JSArray.Length](JSArray.Length)  