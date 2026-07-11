Converts a value to a floating-point number.  
_Available in release 0.11.0_  

## Syntax
_result_ = **Sys.ToFloat** ( _value_ )

## Parameters
- The _value_ parameter specifies the value to convert.

## Example
```qbasic
Import Sys From "lib/lang/system.bas"

Dim myVar As String
myVar = "38.45"
Print Sys.TypeOf(myVar)

myVar = Sys.ToFloat(myVar)
Print myVar
Print Sys.TypeOf(myVar)
```
### Output
```
string
 38.45
number
```

## See Also
[Sys.ToBoolean](Sys.ToBoolean)  
[Sys.ToInteger](Sys.ToInteger)
[Sys.ToString](Sys.ToString)  
