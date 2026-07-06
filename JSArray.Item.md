Returns the value of an array at the specified index.  
_Available in release 0.11.0_

## Syntax
_result_ = **JSArray.Item** (_a_, _index%_)

## Parameters
* The _a_ parameter contains the native Javascript array on which the operation will be performed.
* _index%_ specifies the 0-based index of the item to retrieve from the array.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim colors As Object
colors = JSArray.Create("red", "green", "blue", "orange", "yellow", "white")

Print JSArray.Item(colors, 0)
Print JSArray.Item(colors, 3)
```
### Output
```
red
orange
```

## See Also
[JSArray.Create](JSArray.Create)  
[JSArray.At](JSArray.At)  