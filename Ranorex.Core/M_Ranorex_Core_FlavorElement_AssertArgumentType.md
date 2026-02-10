# FlavorElement.AssertArgumentType Method (Type, Object)

> **Summary:** Validates the type of an argument.


| | FlavorElementAssertArgumentType Method (Type, Object) |
|---|---|

 
> **Summary:** Validates the type of an argument.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyprotected static void AssertArgumentType(
	Type type,
	Object arg
)Protected Shared Sub AssertArgumentType ( 
	type As Type,
	arg As Object
)
```

 
#### Parameters
 type Type: System Type 
 The asserted type. arg Type: System Object 
 The object to be asserted. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | Thrown if the types do not match. |

 Remarks null is not considered a valid argument. See Also 
#### Reference
 FlavorElement Class AssertArgumentType Overload Ranorex.Core Namespace