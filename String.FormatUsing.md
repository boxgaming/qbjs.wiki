Formats a string using the same format pattern as the PRINT USING keyword.  
_Available in release 0.11.0_

## Syntax
_result$_ = **String.FormatUsing** ( _s$_, _format$_ )

## Parameters
* The _s$_ parameter contains the source string.
* The _format$_ indicates the formatting pattern to use.

## Example
```qbasic
Import String From "lib/lang/string.bas"

Print String.FormatUsing("$###,###.##", 5621.2341)
Print String.FormatUsing("**$###.##", 14.5)
Print String.FormatUsing("First Name: [\    \]", "Doug")
Print String.FormatUsing("Initials - First: [!], Last: [!]", "Doug", "Smith")
```
### Output
```
  $5,621.23
***$14.50
First Name: [Doug  ]
Initials - First: [D], Last: [S]
```

## See Also
[PRINT USING](https://github.com/QB64Official/qb64/wiki/PRINT-USING)