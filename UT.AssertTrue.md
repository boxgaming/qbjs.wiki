Used to verify that a given condition is true.  If not, an error is thrown and execution is stopped.  
The line containing the assertion error will be shown in the console output.  
_Available in release 0.11.0_

## Syntax
**UT.AssertTrue** _value_

## Parameters
* The _value_ parameter contains the variable or expression to test.

## Example
```qbasic
Import UT From "lib/test/unit-test.bas"

Dim i As Integer
i = 23

UT.AssertTrue i < 23
UT.AssertTrue i > 30
```
### Output
```
ERROR : 7 : false is not true
    Error: false is not true
        at Object.sub_AssertTrue (eval at _runProgram (http://localhost:8080/qbjs-ide.js:434:26), <anonymous>:27:29)
        at main (eval at _runProgram (http://localhost:8080/qbjs-ide.js:434:26), <anonymous>:58:13)
        at async eval (eval at _runProgram (http://localhost:8080/qbjs-ide.js:434:26), <anonymous>:61:3)
        at async Object._runProgram [as runProgram] (http://localhost:8080/qbjs-ide.js:435:13)
```

## See Also
[UT.AssertFalse](UT.AssertFalse)     
[UT.AssertEquals](UT.AssertEquals)  