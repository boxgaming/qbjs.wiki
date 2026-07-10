Copies all properties from a source object to a target object.
_Available in release 0.11.0_

## Syntax
**Obj.Assign** _target_, _source_

## Parameters
* The _target_ parameter contains the object to which the _source_ object properties will be applied.
* The _source_ parameter is the object from which the properties will be copied.

## Examples
### _Example 1_: Copy all of the properties of an object to another object
```qbasic
Import Obj From "lib/lang/object.bas"

Dim As Object position1, position2

position1.x = 23
position1.y = 304

Obj.Assign position2, position1

Print position2.x; position2.y
```
### Output
```
 23  304
```

### _Example 2_: Copy all of the properties from one user-defined type to another
```qbasic
Import Obj From "lib/lang/object.bas"

Type Person
    As String firstName, lastName
    As Integer age
End Type

Dim As Person p1, p2
p1.firstName = "Bob"
p1.lastName = "Smith"
p1.age = 35

Obj.Assign p2, p1

Print p2.lastName; ", "; p2.firstName; p2.age
```
### Output
```
Smith, Bob 35
```

## See Also
[JavaScript - Object.assign()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign)