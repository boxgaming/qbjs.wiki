Returns true (-1) if an object has a given property, or false (0) if otherwise.  
_Available in release 0.11.0_

## Syntax
_result_ = **Obj.HasProperty** ( _o_, _pname_ )

## Parameters
* The _o_ parameter contains the object on which the operation will be applied.
* The _pname_ parameter specifies the name of the property to test.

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
[Obj.DeleteProperty](Obj.DeleteProperty)  
[Obj.GetProperty](Obj.GetProperty)  
[Obj.Keys](Obj.Keys)  
[Obj.SetProperty](Obj.SetProperty)  