Specifies the Function(s), Sub(s) and/or Const(s) which will be accessible to programs importing the module. 

## Syntax
**Export** _sourceItem_ [As _externalAlias_]

## Parameters
* The _sourceItem_ specifies the name of the Functions, Subs or Const to export for use by the calling program.
* The optional _externalAlias_ specifies an alternate name for the exported item.  If not specified the internal name will be used.
* Multiple comma-separated source items can be specified per Export line.

## Example
_Example 1: Export methods from a sample user-defined math library._
```vb
Export increment As Plus1
Export factorial AS Factorial
 
Function increment (num)
    increment = num + 1
End Function
 
Function factorial (num)
    Dim res
    $If Javascript Then
        if (num === 0 || num === 1) {
            num = 1;
        }
        else {
            for (var i = num - 1; i >= 1; i--) {
                num *= i;
            }
       }
    $End If
    factorial = num
End Function
```

## See Also
[Import](Import)  
[IncludeJS](IncludeJS)