Prints a message to the console.  
When the program is run from the IDE the message will show in the Console output tab. Otherwise, the message will be printed to the browser's console output.

## Syntax
**Console.Echo** _msg$_

## Parameters
* The _msg$_ parameter contains the text which will be written to the console.

## Examples
_Example1_: Print a message to the console
```vb
Import Console From "lib/web/console.bas"

Print "This message will be printed on the screen."
Console.Echo "This message will be printed in the console."
```

## See Also
[Console.Log](Console.Log)