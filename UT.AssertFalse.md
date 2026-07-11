Used to verify that a given condition is false.  If not, an error is thrown and execution is stopped.  
The line containing the assertion error will be shown in the console output.  
_Available in release 0.11.0_

## Syntax
**UT.AssertFalse** _value_

## Parameters
* The _value_ parameter contains the variable or expression to test.

## Example
```qbasic
Import UT From "lib/test/unit-test.bas"

MkDir "temp2"

UT.AssertFalse _DirExists("temp")
UT.AssertFalse _DirExists("temp2")
```
### Output
```
ERROR : 6 : -1 is not false
    Error: -1 is not false
        at Object.sub_AssertFalse (eval at _runProgram (http://localhost:8080/qbjs-ide.js:434:26), <anonymous>:36:29)
        at main (eval at _runProgram (http://localhost:8080/qbjs-ide.js:434:26), <anonymous>:58:13)
        at async eval (eval at _runProgram (http://localhost:8080/qbjs-ide.js:434:26), <anonymous>:60:3)
        at async Object._runProgram [as runProgram] (http://localhost:8080/qbjs-ide.js:435:13)
```

## See Also
[UT.AssertEquals](UT.AssertEquals)  
[UT.AssertFalse](UT.AssertFalse)