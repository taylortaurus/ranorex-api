# RowCollection Class

> **Summary:** Represents a collection of Row instances.


| | RowCollection Class |
|---|---|

 
> **Summary:** Represents a collection of [Row](T_Ranorex_Core_Data_Row.md) instances.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Data RowCollection 
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic sealed class RowCollection : IList<Row>, 
	ICollection<Row>, IEnumerable<Row>, IEnumerablePublic NotInheritable Class RowCollection
	Implements IList(Of Row), ICollection(Of Row), 
	IEnumerable(Of Row), IEnumerable
```

 
The RowCollection type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [RowCollection](M_Ranorex_Core_Data_RowCollection__ctor.md) | Initializes a new instance of the RowCollection class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Columns](P_Ranorex_Core_Data_RowCollection_Columns.md) | Gets the column collection this collection is bound to. |
| | [Count](P_Ranorex_Core_Data_RowCollection_Count.md) | Gets the number of rows contained in the collection. |
| | [IsReadOnly](P_Ranorex_Core_Data_RowCollection_IsReadOnly.md) | Gets a value indicating whether the collection is read-only. |
| | [Item](P_Ranorex_Core_Data_RowCollection_Item.md) | Gets or sets the [Row](T_Ranorex_Core_Data_Row.md) at the specified index. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Add( Object )](M_Ranorex_Core_Data_RowCollection_Add_1.md) | Adds a new row containing the specified values. |
| | [Add( String )](M_Ranorex_Core_Data_RowCollection_Add_2.md) | Adds a new row containing the specified values. |
| | [Add(Row)](M_Ranorex_Core_Data_RowCollection_Add.md) | Adds the specified row. |
| | [Clear](M_Ranorex_Core_Data_RowCollection_Clear.md) | Removes all rows from the collection. |
| | [Contains](M_Ranorex_Core_Data_RowCollection_Contains.md) | Determines whether the collection contains the specified row. |
| | [CopyTo](M_Ranorex_Core_Data_RowCollection_CopyTo.md) | Copies the rows of the collection to an [Array](https://docs.microsoft.com/dotnet/api/system.array), starting at a particular [Array](https://docs.microsoft.com/dotnet/api/system.array) index. |
| | [CreateCopy](M_Ranorex_Core_Data_RowCollection_CreateCopy.md) | Creates a deep copy of this collection. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetEnumerator](M_Ranorex_Core_Data_RowCollection_GetEnumerator.md) | Returns an enumerator that iterates through the collection. |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [IndexOf](M_Ranorex_Core_Data_RowCollection_IndexOf.md) | Determines the index of a specific item in the collection. |
| | [Insert](M_Ranorex_Core_Data_RowCollection_Insert.md) | Inserts the row at the specified index. |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Remove](M_Ranorex_Core_Data_RowCollection_Remove.md) | Removes the specified row. |
| | [RemoveAt](M_Ranorex_Core_Data_RowCollection_RemoveAt.md) | Removes the row at the specified index. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core.Data Namespace