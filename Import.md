Provides the ability to include library "modules" from external source files into your program. 

## Syntax
**Import** _alias_ From _sourcePath$_

## Parameters
* The _alias_ specifies the prefix that will be used when referencing Functions, Subs or Consts that have been exported for use by the library.
* The _sourcePath_ specifies the relative or absolute URL of the library module to import.

## Example
_Example 1: Dynamically create html elements and add them to the current page using the standard Dom library._
```vb
Import Dom From "lib/web/dom.bas"

Dim div
div = Dom.Create("div")
Dom.Create "button", div, "Push Me"
```
_Example 2: Import user-defined libraries._
```vb
Import MyLib From "https://raw.githubusercontent.com/boxgaming/qbjs/main/samples/include/test.bas"
Import Maths From "https://raw.githubusercontent.com/boxgaming/qbjs/main/samples/include/maths.bas"
 
MyLib.DoStuff          ' Call exported sub
Print MyLib.GetThings  ' Call exported function
 
Print Maths.Factorial(10)
Print Maths.Plus1(11)
```

## See Also
[Export](Export)