# FlavorElement.AssertArgumentType Method (Type, Object, Boolean)

> **Summary:** Validates the type of an argument.


| | FlavorElementAssertArgumentType Method (Type, Object, Boolean) |
|---|---|

 
> **Summary:** Validates the type of an argument.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyprotected static void AssertArgumentType(
	Type type,
	Object arg,
	bool allowNull
)Protected Shared Sub AssertArgumentType ( 
	type As Type,
	arg As Object,
	allowNull As Boolean
)
```

 
#### Parameters
 type Type: System Type 
 The asserted type. arg Type: System Object 
 The object to be asserted. allowNull Type: System Boolean 
 A value specifying whether null is a valid argument. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | Thrown if the types do not match. |

 See Also 
#### Reference
 FlavorElement Class AssertArgumentType Overload Ranorex.Core Namespace