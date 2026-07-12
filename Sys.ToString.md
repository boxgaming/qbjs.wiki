Converts a value to a string.  
_Available in release 0.11.0_  

## Syntax
_result_ = **Sys.ToString** ( _value_ )

## Parameters
- The _value_ parameter specifies the value to convert.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"
Import Sys From "lib/lang/system.bas"

Dim myVar
myVar = Sys.ToString(123.23)
Print Sys.TypeOf(myVar); " - "; myVar

myVar = Sys.ToString(true)
Print Sys.TypeOf(myVar); " - "; myVar

Dim a
a = JSArray.Create("red", "green", "blue")
myVar = Sys.ToString(a)
Print Sys.TypeOf(myVar); " - "; myVar
```
### Output
```
string - 123.23
string - true
string - red,green,blue
```

## See Also
[Sys.ToBoolean](Sys.ToBoolean)  
[Sys.ToInteger](Sys.ToInteger)  
[Sys.ToFloat](Sys.ToFloat)  