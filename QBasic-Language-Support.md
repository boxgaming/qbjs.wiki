QBJS supports a large subset of the QBasic and QB64 syntax as well as native support for the GX API.  
The following standard keywords are currently supported: [Supported Keywords](Supported-Keywords).

Current limitations include:
* Variables must be declared with a DIM/REDIM statement
  * STATIC variables are not currently supported.
* All mathematical operators are supported with the exception of the integer division operator ( \\ )
* All conditional operations are supported with the exception of XOR
* All data types including custom TYPEs are supported with the exception of the following:
  * Fixed length strings are not supported (String*n)
  * QB64 data types
    * _BIT type with specific length (_BIT*n)
    * _MEM data type is not supported
* QB64 precompiler directives (e.g. $Include, $Checking) are currently ignored