Removes a property by name from a given object.  
_Available in release 0.11.0_

## Syntax
**Obj.DeleteProperty** _o_, _pname_

## Parameters
* The _o_ parameter contains the object on which the operation will be applied.
* The _pname_ parameter specifies the name of the property which will be removed.

## Examples
### _Example 1_: Remove a property from an object.
```qbasic
Import Obj From "lib/lang/object.bas"

Dim As Object person
person.lastName = "Jones"
person.firstName = "Fred"
person.age = 30

Print Obj.HasProperty(person, "age")
Print person.age

Obj.RemoveProperty person, "age"

Print Obj.HasProperty(person, "age")
Print person.age
```
### Output
```
-1
 30
 0
undefined
```

## See Also
[Obj.GetProperty](Obj.GetProperty)  
[Obj.HasProperty](Obj.HasProperty)  
[Obj.Keys](Obj.Keys)  
[Obj.SetProperty](Obj.SetProperty)  