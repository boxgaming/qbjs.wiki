Returns a copy of a portion of an array into a new array object selected from a specified starting and ending index.  
_Available in release 0.11.0_

## Syntax
_newArray_ = **JSArray.Slice** ( _a_, _start%_ [, _end%_] )

## Parameters
* The _a_ parameter contains the native JavaScript array on which the operation will be performed.
* The _start%_ parameter indicates the zero-based index at which to start extraction.  If not specified, all elements to the end of the array will be exctracted.
* The optional _end%_ parameter indicates the zero-based index at which to end extraction.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim animals As Object
animals = JSArray.Create("ant", "bison", "camel", "duck", "elephant")

Print JSArray.Slice(animals, 2)
Print JSArray.Slice(animals, 2, 4)
Print JSArray.Slice(animals, 1, 5)
```
### Output
```
camel,duck,elephant
camel,duck
bison,camel,duck,elephant
```

## See Also
[JSArray.Create](JSArray.Create)     
[JSArray.Splice](JSArray.Splice)  
[JavaScript - Array.slice()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)