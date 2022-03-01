QBJS supports a large subset of the QBasic and [QB64](https://forum.qb64.org) syntax as well as native support for the [GX](https://github.com/boxgaming/gx/wiki) API.  
The following standard keywords are currently implemented: [Supported Keywords](Supported-Keywords).

## QBasic Compatibility
Much effort has been made to allow QBJS to be as compatible as possible with applications built with classic QBasic and QB64. At the same time, another aspiration of this project is to allow access to powerful features of the browser's javascript engine.  In an effort to balance these goals the following differences exist between QBJS and QBasic/QB64.

### Differences from QBasic
* All variables must be declared
* Subs and function parameters are [pass by value](#pass-by-value) instead of pass by reference
* Goto, GoSub and labels are not supported
* Bitwise operators are unsupported at present
* Integer division operator is unsupported at present
* Logical XOR operator is unsupported at present
* Limited support of [metacommands](#metacommands)

### Functionality New to QBJS
* Functions can return arrays and custom types
* Functions do not require type suffix to return non-single values
* QBJS takes advantage of [weak typing](#flexible-typing)
* Support for [associative arrays](#associative-arrays) (i.e. hashtable, dictionary)
* [Inline javascript](#metacommands)

### Known Issues
* Keywords that perform a system wait or sleep (_Delay, _Limit, Sleep) do not wait correctly when called from a Sub  
The behavior works as expected when run from the main program code block.
* Keywords that perform a system wait (_Delay, _Limit, Sleep, Print, Input, Line Input) error when called from a Function
* Declaring arrays
  * (x To y) syntax not supported at present (e.g. Dim myArray(0 To 10))
  * Multi-dimensional arrays are not initialized correctly unless using the "Dim As Type" format (e.g. Dim As Integer myArray(10, 20))
* Single-line If/Then/Else statements are not converted correctly at present
* Single-line If/Then statements with ":" to combine additional lines do not work correctly at present
* Code editor
  * Syntax highlighting rules are incomplete.
  * Indentation rules do not work correctly for combined line statements.  This would include single-line IF/THEN statements as well as lines combined with ":".
* Function calls prefixed with the negative operator (e.g. -_WIDTH) are not converting properly.  
  Workaround: Wrap function call in extra parenthesis (e.g. -(__WIDTH) )
* Nested custom types are not currently supported

_**NOTE**: This list enumerates outstanding, known issues with the current live release and will be updated as updates are made to the system.  This is focused on issues with currently implemented features.  Planned new functionality and features will be maintained on the [[Roadmap]] page.  Known issues for specific keywords are indicated on the [[Supported Keywords]] page._


## Variable Declaration
All variables must be declared with a DIM or REDIM statement. Errors will occur if a variable is referenced before it is declared.  
Static variables are not currently supported but this is planned.

## Data Types
All data types from QBasic and QB64 (including custom types) are supported with the exception of the following:
* Fixed length strings (String*n)
* _BIT type with specific length (_BIT*n)
* _MEM data type

### Flexible typing
QBJS takes advantage of the fact that the underlying Javascript runtime is not strongly typed.  This allows for a more flexible variable assignment than would have been allowed in traditional QBasic.  For example, the following is valid in QBJS, but would cause an error in traditional QBasic:
```vb
Dim a As Integer
a = 3
Print a

a = "test"
Print a
```

## Pass by Value
With traditional QBasic, values passed as arguments to functions and subs are passed by reference by default.  Any changes made to those values in the method will be reflected in the variable which was passed after the method execution has completed.  In QBJS, however, all values are passed by value.  Consider the following example:
```vb
Dim x as Integer
x = 3
Print "result: "; Increment(x)
Print "x:      "; x

Function Increment (n as Integer)
    n = n + 1
    Increment = n
End Function
```
In QBasic/QB64 this would output:
```
result: 4
x:      4
```
However, in QBJS the result would be:
```
result: 4
x:      3
```
To be more precise, what is passed by value in QBJS is the _pointer_ to the original value.  This means that while assigning the variable to a new value will not affect the value of the original variable (as shown above), if the value passed as the method argument is a complex variable (i.e. a custom type or array) and an element of that variable is modified, the change will be also reflected in the original variable.  For example:
```vb
Type Position
    x As Integer
    y As Integer
End Type

Dim testPos As Position
testPos.x = 35
testPos.y = 45

UpdatePosition testPos

Print "x: "; testPos.x
Print "y: "; testPos.y

Sub UpdatePosition (p As Position)
    p.x = p.x * 2
    p.y = p.y + 10
End Sub
```
If executed in QBasic/QB64 or QBJS, the result will be the same:
```
x: 70
y: 55
```
However, if we alter this example slightly to assign a new value to the p variable like so:
```vb
Type Position
    x As Integer
    y As Integer
End Type

Dim testPos As Position
testPos.x = 35
testPos.y = 45

UpdatePosition testPos

Print "x: "; testPos.x
Print "y: "; testPos.y

Sub UpdatePosition (p As Position)
    Dim p1 As Position
    p1.x = p.x * 2
    p1.y = p.y + 10
    p = p1
End Sub
```
We will see the same result as above when executed with QBasic/QB64.  However, in QBJS, because we reassigned what p was pointing to in the UpdatePosition function, this results in the original values being printed in the program output:
```
x: 35
y: 45
```

## Operators
* All mathematical operators are supported with the exception of the integer division operator ( \\ ).
* All logical operations are supported with the exception of XOR
* Bitwise operations are not supported at present

## Associative Arrays
In addition to support for standard QBasic arrays, QBJS also provides the ability to create associative arrays, also called hashtable, map, or dictionary.
```vb
Dim stnames(0) As String
stnames("CA") = "California"
stnames("NY") = "New York"
stnames("KY") = "Kentucky" 

Print "Name: "; stnames("KY")
```

## Metacommands
QBasic and QB64 support a number of metacommands prefixed with '$' (e.g. $Include, $Dynamic). All metacommands are currently ignored by QBJS with one exception.  Any content included between the $If Javascript...$End If will be evaluated as native javascript.
```vb
Dim n as Integer
Input "Enter a number: ", n
If n > 8 Then
    $IF Javascript
        alert("That number is too large");
    $End If
End If
```
Full support of the $If, $ElseIf, $Else and $Include metacommands is planned for future inclusion.
