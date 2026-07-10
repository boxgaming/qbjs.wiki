Returns an array of a given object's property names.  
_Available in release 0.11.0_

## Syntax
_propertyNames()_ = **Obj.Keys** ( _o_ )

## Parameters
* The _o_ parameter contains the object on which the operation will be applied.

## Examples
### _Example 1_: Remove a property from an object.
```qbasic
Import Obj From "lib/lang/object.bas"

Dim As Object person
person.lastName = "Jones"
person.firstName = "Fred"
person.age = 30

ReDim props(0) As String
props = OBJ.Keys(person)

Dim i As Integer
For i = 1 To UBound(props)
    Print props(i)
Next i
```
### Output
```
firstName
lastName
age
```

## See Also
[Obj.GetProperty](Obj.GetProperty)  
[Obj.HasProperty](Obj.HasProperty)  
[Obj.RemoveProperty](Obj.RemoveProperty)  
[Obj.SetProperty](Obj.SetProperty)  