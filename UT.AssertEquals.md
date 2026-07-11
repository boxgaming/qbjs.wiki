Used to verify that two values are equal.  If not, an error is thrown and execution is stopped.  
The line containing the assertion error will be shown in the console output.  
_Available in release 0.11.0_

## Syntax
**UT.AssertFalse** _value1_, _value2_

## Parameters
* The _value1_ and _value2_ parameters contain the variables or expressions to test.

## Example
```qbasic
Import UT From "lib/test/unit-test.bas"

Dim As String fullName, firstName, lastName
firstName = "John"
lastName = "Doe"
fullName = lastName + ", " + firstName

UT.AssertEquals fullName, "Doe, John"

Dim As Integer sum
sum = 2 + 2

UT.AssertEquals sum, 5
```
### Output
```
ERROR : 13 : 4 <> 5
    Error: 4 <> 5
        at Object.sub_AssertEquals (eval at _runProgram (http://localhost:8080/qbjs-ide.js:434:26), <anonymous>:18:29)
        at main (eval at _runProgram (http://localhost:8080/qbjs-ide.js:434:26), <anonymous>:63:13)
        at async eval (eval at _runProgram (http://localhost:8080/qbjs-ide.js:434:26), <anonymous>:65:3)
        at async Object._runProgram [as runProgram] (http://localhost:8080/qbjs-ide.js:435:13)
```

## See Also
[UT.AssertFalse](UT.AssertFalse)  
[UT.AssertTrue](UT.AssertFalse)  