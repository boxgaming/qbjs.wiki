Applies a function against an accumulator and each value of the array (from right-to-left) to reduce it to a single value.  
See also [JSArray.Reduce](JSArray.Reduce) for left-to-right.  
_Available in release 0.11.0_

## Syntax
**JSArray.ReduceRight** _a_, _callbackFn_ [,_initialValue_]

## Parameters
* The _a_ parameter contains the native Javascript array on which the operation will be performed.
* The _callbackFn_ parameter specifies a function to execute for each element in the array. Its return value becomes the value of the _accumulator_ parameter on the next invocation of callbackFn. For the last invocation, the return value becomes the return value of **Reduce**. The function is called with the following arguments:
  * _accumulator_  
    The value resulting from the previous call to callbackFn. On the first call, its value is _initialValue_ if the latter is specified; otherwise, its value is set to the first element in the array.
  * _currentValue_  
    The value of the current element. On the first call, its value is the first array element if initialValue is specified; otherwise, its value is set to the second array element.
  * _currentIndex_  
  The index position of currentValue in the array. On the first call, its value is 0 if initialValue is specified, otherwise 1.
  * array  
  The array **Reduce** was called upon.
* If the optional _initialValue_ is specified, callbackFn starts executing with the first value in the array as _currentValue_. If _initialValue_ is not specified, _accumulator_ is initialized to the first value in the array, and _callbackFn_ starts executing with the second value in the array as currentValue.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim colors As Object
colors = JSArray.Create("red", "green", "blue", "orange", "yellow")

Print JSArray.ReduceRight(colors, @ReverseConcat)

Print JSArray.ReduceRight(colors, @ReverseConcat, "COLORS")


Function ReverseConcat (accumulator, currentValue, index, array)
    ReverseConcat = accumulator + "|" + index + ":" + currentValue
End Function

Function ReverseConcat2 (accumulator, currentValue, index, array)
    ReverseConcat2 = accumulator + "|" + (index+1) + "/" + array.length + ":" + currentValue
End Function
```
### Output
```
yellow|orange|blue|green|red
COLORS|5/5:yellow|4/5:orange|3/5:blue|2/5:green|1/5:red
```

## See Also
[JSArray.Create](JSArray.Create)  
[JSArray.ForEach](JSArray.ForEach)  
[JSArray.Reduce](JSArray.Reduce)  
[Javascript - Array.reduceRight()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduceRight)