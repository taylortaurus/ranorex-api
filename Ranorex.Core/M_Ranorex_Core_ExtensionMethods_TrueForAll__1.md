# ExtensionMethods.TrueForAll(T) Method

> **Summary:** Determines whether every item returned by enumerable matches the conditions defined by the specified predicate.


| | ExtensionMethodsTrueForAllT Method |
|---|---|

 
> **Summary:** Determines whether every item returned by enumerable matches the conditions defined by the specified predicate.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool TrueForAll<T>(
	IEnumerable<T> enumerable,
	Predicate<T> match
)
Public Shared Function TrueForAll(Of T) ( 
	enumerable As IEnumerable(Of T),
	match As Predicate(Of T)
) As Boolean
```

 
#### Parameters
 enumerable Type: System.Collections.Generic IEnumerable T 
 An IEnumerable T instance. match Type: System Predicate T 
 The Predicate T delegate that defines the conditions to check against the items. 
#### Type Parameters
 T The type of the items returned by enumerable . 
#### Return Value
 Type: Boolean 
 true if every item returned by enumerable matches the conditions defined by the specified predicate; otherwise, false . If the enumerable returns no items, the return value is true . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | enumerable or match is a null reference. |

 See Also 
#### Reference
 ExtensionMethods Class Ranorex.Core Namespace