Creates a new instance of a native JavaScript type.  
_Available in release 0.11.0_

## Syntax
_obj_ = **Sys.Construct** ( _className$_ [, thisArg, _arg1_, _arg2_, ... _argN] )

## Parameters
- The _className$_ parameter specifies the name of the native JavaScript type to create.
- The optional _thisArg_ parameter specifies the parent scope of the constructor.  If not specified, the global scope will be used.
- Optional _arg_ parameters will be passed to the type constructor in the order listed. 

## Example
```qbasic
Import Sys From "lib/lang/system.bas"

Dim d As Object
d = Sys.Construct("Date")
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