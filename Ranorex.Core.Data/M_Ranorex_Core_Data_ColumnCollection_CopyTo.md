# ColumnCollection.CopyTo Method

> **Summary:** Copies the elements of the collection to an Array, starting at a particular Array index.


| | ColumnCollectionCopyTo Method |
|---|---|

 
> **Summary:** Copies the elements of the collection to an [Array](https://docs.microsoft.com/dotnet/api/system.array), starting at a particular [Array](https://docs.microsoft.com/dotnet/api/system.array) index.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void CopyTo(
	Column[] array,
	int arrayIndex
)Public Sub CopyTo ( 
	array As Column(),
	arrayIndex As Integer
)
```

 
#### Parameters
 array Type: Ranorex.Core.Data Column 
 The one-dimensional Array that is the destination of the elements copied from the collection. The Array must have zero-based indexing. arrayIndex Type: System Int32 
 The zero-based index in array at which copying begins. 
#### Implements
 ICollection T CopyTo( T , Int32) 
 Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | array is null. |
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | arrayIndex is less than 0. |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | array is multidimensional. -or- arrayIndex is equal to or greater than the length of array . -or- The number of elements in the source collection is greater than the available space from arrayIndex to the end of the destination array . |

 See Also 
#### Reference
 ColumnCollection Class Ranorex.Core.Data Namespace