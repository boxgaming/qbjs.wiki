Removes all values from a given array.  
_Available in release 0.11.0_

## Syntax
**JSArray.Clear** _a_ 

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
[JSArray.Length](JSArray.Length)  