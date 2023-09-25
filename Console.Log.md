Logs a message to the console.  
When the program is run from the IDE the message will show in the Console output tab. Otherwise, the message will be logged to the browser's console output.  The log level and current program source line will prefix the written log message.

## Syntax
**Console.Log** _msg$_[, _logLevel$_]

## Parameters
* The _msg$_ parameter contains the text which will be written to the console.
* The optional _logLevel$_ parameter specifies the log level to use. If the specified log level severity is equal to or greater than the current log level the message will be written to the console.  If not specified, this parameter defaults to INFO.

## Examples
_Example1_: Write a log message to the console
```vb
Import Console From "lib/web/console.bas"

Console.LogLevel Console.DEBUG

Console.Log "This is an info message."
Console.Log "This is a trace message, it will be ignored.", Console.TRACE
```
## See Also
[Console.LogLevel](Console.LogLevel)
[Console.Echo](Console.Echo)