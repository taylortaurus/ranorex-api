# ExtensionMethods.CastingEnumerable(T) Class

> **Summary:** Converts a non-generic IEnumerable instance to a generic IEnumerableT by casting each element to T.


| | ExtensionMethodsCastingEnumerableT Class |
|---|---|

 
> **Summary:** Converts a non-generic [IEnumerable](https://docs.microsoft.com/dotnet/api/system.collections.ienumerable) instance to a generic [IEnumerable T ](https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1) by casting each element to T .
 Inheritance Hierarchy System Object 
 Ranorex.Core ExtensionMethods CastingEnumerable T 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class CastingEnumerable<T> : IEnumerable<T>, 
	IEnumerable
Public Class CastingEnumerable(Of T)
	Implements IEnumerable(Of T), IEnumerable
```

 
#### Type Parameters
 T The type to cast the items in the non-generic enumerable to. 
The ExtensionMethods CastingEnumerable T type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [ExtensionMethods CastingEnumerable T ](M_Ranorex_Core_ExtensionMethods_CastingEnumerable_1__ctor.md) | Initializes a new instance of the ExtensionMethods CastingEnumerable T class. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetEnumerator](M_Ranorex_Core_ExtensionMethods_CastingEnumerable_1_GetEnumerator.md) | Returns an enumerator that returns the items in the original non-generic enumerator casted to T . |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core Namespace