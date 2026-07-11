Calls a native JavaScript function.  
_Available in release 0.11.0_

## Syntax
_result_ = **Sys.Call** ( _func_ [, _thisArg_, _arg1_, _arg2_, ... _argN] )

_OR_

**Sys.Call** _func_ [, _thisArg_, _arg1_, _arg2_, ... _argN]

## Parameters
- The _func_ parameter specifies the native JavaScript method to execute.
- The optional _thisArg_ parameter is the value of _this_ provided for the call to _func_.  If not provided, will be replaced with the global object (globalThis).
- Optional _arg_ parameters will be passed to _func_ in the order listed. 

## Example
```qbasic
Import Sys From "lib/lang/system.bas"

Dim b64 As String
b64 = Base64Encode("This is a test string")
Print b64
Print Base64Decode(b64)
Print
Print GetUUID
Print
Dim d As Object
d = Sys.InstanceOf("Date")
Print "Raw:    "; d
Print "Year:   "; Sys.Call(d.getFullYear, d)
Print "Locale: "; Sys.Call(d.toLocaleString, d)

Function Base64Encode (value As String)
    Base64Encode = Sys.Call(globalThis.btoa, , value)
End Function

Function Base64Decode (value As String)
    Base64Decode = Sys.Call(globalThis.atob, , value)
End Function

Function GetUUID
    GetUUID = Sys.Call(globalThis.crypto.randomUUID, globalThis.crypto)
End Function
```
### Output
```
Print ESC to exit...
VGhpcyBpcyBhIHRlc3Qgc3RyaW5n
This is a test string

b9f39c45-b4f4-46bc-b78c-483529431b74

Raw:    Sat Jul 11 2026 10:54:25 GMT-0500 (Central Daylight Time)
Year:   2026
Locale: 7/11/2026, 10:54:25 AM
```

## See Also
[Sys.Await](Sys.Await)  
[Sys.InstanceOf](Sys.InstanceOf)  
[JavaScript - Function.prototype.apply()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/apply)