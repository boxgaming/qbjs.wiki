Changes all elements within a range of indices in an array to a static value. It returns the modified array.  
_Available in release 0.11.0_

## Syntax
_result_ = **JSArray.Fill** ( _a_, _value_, _start%_, _end%_ )

## Parameters
* The _a_ parameter contains the native Javascript array on which the operation will be performed.
* The _value_ parameter specifies the number, string or object.
* The optional _start%_ parameter specifies the index at which the fill operation will start. If not specified, the entire array will be filled with the provided _value_.
* The optional _end%_ parameter specifies the index at which the fill operation will stop.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim numArray As Object
numArray = JSArray.Create(1, 2, 3, 4)

' Fill with 0 from position 2 until position 4
numArray = JSArray.Fill(numArray, 0, 2, 4)
Print JSArray.Join(numArray)

' Fill with 5 from position 1
numArray = JSArray.Fill(numArray, 5, 1)
Print JSArray.Join(numArray)

numArray = JSArray.Fill(numArray, 6)
Print JSArray.Join(numArray)
```
### Output
```
1,2,0,0
1,5,5,5
6,6,6,6
```

## See Also
[JSArray.Create](JSArray.Create)  
[JSArray.Join](JSArray.Join)  
[Javascript - Array.fill()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/fill)