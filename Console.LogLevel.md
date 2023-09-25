Gets or sets the current console log level.

## Syntax
_logLevel&_ = **Console.LogLevel**  
**Console.LogLevel** _logLevel&_

The following log levels can be set with this method:  
NONE, FATAL, ERROR, WARN, INFO, DEBUG, TRACE, ALL

Calls to Console.Log of equal or greater severity will be written to the console output.  For example, if the log level is set to WARN, all messages logged at WARN, ERROR and FATAL will be displayed in the console while INFO, DEBUG and TRACE messages will be ignored.

## Examples
_Example 1_: Set the log level to DEBUG.
```vb
Import Console From "lib/web/console.bas"

Console.LogLevel Console.DEBUG

Console.Log "This is an info message.", Console.INFO
Console.Log "This is a trace message, it will be ignored.", Console.TRACE
```

## See Also
[Console.Log](Console.Log)