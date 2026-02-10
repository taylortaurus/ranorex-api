# ColumnCollection Class

> **Summary:** Represents a collection of Column instances.


| | ColumnCollection Class |
|---|---|

 
> **Summary:** Represents a collection of [Column](T_Ranorex_Core_Data_Column.md) instances.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Data ColumnCollection 
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic sealed class ColumnCollection : IList<Column>, 
	ICollection<Column>, IEnumerable<Column>, IEnumerablePublic NotInheritable Class ColumnCollection
	Implements IList(Of Column), ICollection(Of Column), 
	IEnumerable(Of Column), IEnumerable
```

 
The ColumnCollection type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [ColumnCollection](M_Ranorex_Core_Data_ColumnCollection__ctor.md) | Initializes a new instance. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Count](P_Ranorex_Core_Data_ColumnCollection_Count.md) | Gets the number of elements contained in the collection. |
| | [IsReadOnly](P_Ranorex_Core_Data_ColumnCollection_IsReadOnly.md) | Gets a value indicating whether the collection is read-only. |
| | [Item Int32 ](P_Ranorex_Core_Data_ColumnCollection_Item.md) | Gets or sets the [Column](T_Ranorex_Core_Data_Column.md) at the specified index. |
| | [Item String ](P_Ranorex_Core_Data_ColumnCollection_Item_1.md) | Gets the [Column](T_Ranorex_Core_Data_Column.md) with the specified ColumnHeader name. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Add](M_Ranorex_Core_Data_ColumnCollection_Add.md) | Adds the specified ColumnHeader to this collection. |
| | [Clear](M_Ranorex_Core_Data_ColumnCollection_Clear.md) | Removes all items from the collection. |
| | [Contains(String)](M_Ranorex_Core_Data_ColumnCollection_Contains_1.md) | Determines whether this collection contains a [Column](../Ranorex/T_Ranorex_Column.md) with the specified columnName . |
| | [Contains(Column)](M_Ranorex_Core_Data_ColumnCollection_Contains.md) | Determines whether the collection contains the specified ColumnHeader. |
| | [CopyTo](M_Ranorex_Core_Data_ColumnCollection_CopyTo.md) | Copies the elements of the collection to an [Array](https://docs.microsoft.com/dotnet/api/system.array), starting at a particular [Array](https://docs.microsoft.com/dotnet/api/system.array) index. |
| | [CreateCopy](M_Ranorex_Core_Data_ColumnCollection_CreateCopy.md) | Creates a deep copy of this collection. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetEnumerator](M_Ranorex_Core_Data_ColumnCollection_GetEnumerator.md) | Returns an enumerator that iterates through the collection. |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [IndexOf(String)](M_Ranorex_Core_Data_ColumnCollection_IndexOf_1.md) | Determines the index of the ColumnHeader with the specified columnName within this collection. |
| | [IndexOf(Column)](M_Ranorex_Core_Data_ColumnCollection_IndexOf.md) | Determines the index of a specific ColumnHeader in the collection. |
| | [Insert](M_Ranorex_Core_Data_ColumnCollection_Insert.md) | Inserts a column at the specified index. |
| | [MakeReadOnly](M_Ranorex_Core_Data_ColumnCollection_MakeReadOnly.md) | Makes this collection read only. |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Remove](M_Ranorex_Core_Data_ColumnCollection_Remove.md) | Removes the first occurrence of the specified column. |
| | [RemoveAt](M_Ranorex_Core_Data_ColumnCollection_RemoveAt.md) | Removes the ColumnHeader at the specified index. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core.Data Namespace