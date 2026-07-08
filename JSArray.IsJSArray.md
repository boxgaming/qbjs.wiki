Detects whether the specified variable is a native JavaScript array.  
The result is returned as a QBasic-style boolean: 0 for False, -1 for True.  
_Available in release 0.11.0_

## Syntax
_result%_ = **JSArray.IsJSArray** ( _a_  )

## Parameters
* The _a_ parameter contains the array variable to test.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim animals As Object
animals = JSArray.Create("ant", "bison", "camel", "duck", "elephant")

Dim vegetables(3) As String
vegetables(1) = "lettuce"
vegetables(2) = "cabbage"
vegetables(3) = "kale"

Print JSArray.IsJSArray(animals)
Print JSArray.IsJSArray(vegetables)
Print JSArray.IsJSArray("string of text")
```
### Output
```
-1
0
0
```

## See Also
[JSArray.Create](JSArray.Create)     
[JSArray.IsQBArray](JSArray.IsQBArray)  