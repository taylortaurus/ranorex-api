# ExtensionMethods.AddRange(T) Method

> **Summary:** Adds the items of the specified enumerable to the end of the collection.


| | ExtensionMethodsAddRangeT Method |
|---|---|

 
> **Summary:** Adds the items of the specified enumerable to the end of the collection.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void AddRange<T>(
	ICollection<T> collection,
	IEnumerable<T> items
)
Public Shared Sub AddRange(Of T) ( 
	collection As ICollection(Of T),
	items As IEnumerable(Of T)
)
```

 
#### Parameters
 collection Type: System.Collections.Generic ICollection T 
 An ICollection T instance. items Type: System.Collections.Generic IEnumerable T 
 The items to add to the collection. 
#### Type Parameters
 T The type of the items in the collection . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | collection or items is a null reference. |

 See Also 
#### Reference
 ExtensionMethods Class Ranorex.Core Namespace