Takes an integer value and returns the item at that index, allowing for positive and negative integers. Negative integers count back from the last item in the array.  
_Available in release 0.11.0_

## Syntax
_result_ = **JSArray.At** (_a_, _index%_)

## Parameters
* The _a_ parameter contains the native Javascript array on which the operation will be performed.
* _index%_ specifies the 0-based index of the item to retrieve from the array. Negative integers count back from the last item in the array.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim colors As Object
colors = JSArray.Create("red", "green", "blue", "orange", "yellow", "white")

Print JSArray.At(colors, 0)
Print JSArray.At(colors, 2)
Print JSArray.At(colors, -1)
Print JSArray.At(colors, -3)
```
### Output
```
red
blue
white
orange
```

## See Also
[JSArray.Create](JSArray.Create)  
[JSArray.Item](JSArray.Item)  
[Javascript - Array.at()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/at)