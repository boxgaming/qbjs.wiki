Returns a new string by concatenating all of the elements the specified array, separated by commas or a specified separator string.  
_Available in release 0.11.0_

## Syntax
_result_ = **JSArray.Join** ( _a_ [, _separator$_] )

## Parameters
* The _a_ parameter contains the native Javascript array on which the operation will be performed.
* The optional _separator$_ parameter specifies the string which should be used to separate the elements in the generated string.  If not specified, the array elments will be separated with a comma "," character.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim numArray As Object
numArray = JSArray.Create(1, 2, 3, 4)

Print JSArray.Join(numArray)
Print JSArray.Join(numArray, " | ")
```
### Output
```
1,2,3,4
1 | 2 | 3 | 4
```

## See Also
[JSArray.Create](JSArray.Create)  
[Javascript - Array.join()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)