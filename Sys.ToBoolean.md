Converts a value to a QBasic-style boolean, -1 for true, 0 for false.  
_Available in release 0.11.0_  

## Syntax
_result_ = **Sys.ToBoolean** ( _value_ )

## Parameters
- The _value_ parameter specifies the value to convert.

## Example
```qbasic
Import Sys From "lib/lang/system.bas"

Print Sys.ToBoolean(false)
Print Sys.ToBoolean(true)
Print Sys.ToBoolean(1 > 2)
Print Sys.ToBoolean(1 < 2)
Print Sys.ToBoolean(3)
Print Sys.ToBoolean(-5)
Print Sys.ToBoolean(0)
```
### Output
```
 0
-1
 0
-1
-1
-1
 0
```

## See Also
[Sys.ToInteger](Sys.ToInteger)  
[Sys.ToFloat](Sys.ToFloat)  
[Sys.ToString](Sys.ToString)  
