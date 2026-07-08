Removes the first element from an array and returns that element.  
_Available in release 0.11.0_

## Syntax
_result_ = **JSArray.Shift** ( _a_ )

## Parameters
* The _a_ parameter contains the native Javascript array on which the operation will be performed.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Import JSArray From "lib/lang/array.bas"

Dim plants As Object
plants = JSArray.Create("broccoli", "cauliflower", "cabbage", "kale", "tomato")

Print JSArray.Shift(plants)
Print JSArray.Join(plants)
Print
Print JSArray.Shift(plants)
Print JSArray.Join(plants)
```
### Output
```
broccoli
cauliflower,cabbage,kale,tomato

cauliflower
cabbage,kale,tomato
```

## See Also
[JSArray.Create](JSArray.Create)  
[JSArray.Join](JSArray.Join)  
[JSArray.Pop](JSArray.Pop)  
[JSArray.Unshift](JSArray.Unshift)  
[JavaScript - Array.shift()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)