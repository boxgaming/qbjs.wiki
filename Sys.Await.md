Calls a native asynchronous JavaScript function and waits for the return.  
_Available in release 0.11.0_

## Syntax
_result_ = **Sys.Await** ( _func_ [, _thisArg_, _arg1_, _arg2_, ... _argN] )

_OR_

**Sys.Await** _func_ [, _thisArg_, _arg1_, _arg2_, ... _argN]

## Parameters
- The _func_ parameter specifies the native JavaScript method to execute.
- The optional _thisArg_ parameter is the value of _this_ provided for the call to _func_.  If not provided, will be replaced with the global object (globalThis).
- Optional _arg_ parameters will be passed to _func_ in the order listed. 

## Example
```qbasic
Import Sys From "lib/lang/system.bas"

Dim res As Object
res = Sys.Await(this.fetch, , "https://raw.githubusercontent.com/boxgaming/qbjs/refs/heads/main/LICENSE")
Print Sys.Await(res.text, res)
```
### Output
```
MIT License

Copyright (c) 2022-2026 boxgaming

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
...
```

## See Also
[Sys.Call](Sys.Call)  
[JavaScript - Function.prototype.apply()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/apply)  
[JavaScript - await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await)