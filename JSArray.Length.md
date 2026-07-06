Returns the number of elements in a given array.

## Syntax
_arrayLength%_ = **JSArray.Length** ( _a_ )

## Parameters
* The _a_ parameter contains the native Javascript array on which the operation will be performed.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim colors As Object
colors = JSArray.Create("red", "green", "blue", "orange", "yellow", "white")
Print JSArray.Length(colors)

JSArray.Clear colors

Print JSArray.Length(colors)
```
### Output
```
6
0
```

## See Also
[JSArray.Create](JSArray.Create)  
[JSArray.Clear](JSArray.Clear)  