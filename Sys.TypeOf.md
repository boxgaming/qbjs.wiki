Returns a string indicating the type of the specified variable's value.  
_Available in release 0.11.0_  

QBJS leverages the underlying flexible typing of JavaScript.  This method will return the actual Javascript type of the passed variable, even if it has been set to a value type that does not match the declared type.

## Syntax
_typeName$_ = **Sys.InstanceOf** ( _variable_ )

## Parameters
- The _className$_ parameter specifies the name of the native JavaScript type to create.
- Optional _arg_ parameters will be passed to constructor in the order listed. 

## Example
```qbasic
Import Sys From "lib/lang/system.bas"

Dim d As Object
d = Sys.InstanceOf("Date")
Print "Raw:    "; d
Print "Year:   "; Sys.Call(d.getFullYear, d)
Print "Locale: "; Sys.Call(d.toLocaleString, d)
```
### Output
```
Raw:    Sat Jul 11 2026 11:20:12 GMT-0500 (Central Daylight Time)
Year:   2026
Locale: 7/11/2026, 11:20:12 AM
```

## See Also
[Sys.Await](Sys.Await)  
[Sys.Call](Sys.Call)  