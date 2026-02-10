# FlavorElement.AssertArgumentTypes Method (Type[], Object[], Boolean[])

> **Summary:** Validates a list of argument objects against a list of types.


| | FlavorElementAssertArgumentTypes Method (Type, Object, Boolean) |
|---|---|

 
> **Summary:** Validates a list of argument objects against a list of types.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyprotected static void AssertArgumentTypes(
	Type[] types,
	Object[] args,
	bool[] allowNull
)Protected Shared Sub AssertArgumentTypes ( 
	types As Type(),
	args As Object(),
	allowNull As Boolean()
)
```

 
#### Parameters
 types Type: System Type 
 The list of types. args Type: System Object 
 The list of argument instances. allowNull Type: System Boolean 
 A list of values specifying whether null is a valid argument. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | Thrown if the argument count or argument types do not match. |

 See Also 
#### Reference
 FlavorElement Class AssertArgumentTypes Overload Ranorex.Core Namespace