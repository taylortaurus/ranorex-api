# RowCollection.Item Property

> **Summary:** Gets or sets the Row at the specified index.


| | RowCollectionItem Property |
|---|---|

 
> **Summary:** Gets or sets the [Row](T_Ranorex_Core_Data_Row.md) at the specified index.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Row this[
	int index
] { get; set; }Public Default Property Item ( 
	index As Integer
) As Row
	Get
	Set
```

 
#### Parameters
 index Type: System Int32 
 
#### Property Value
 Type: Row 
#### Implements
 IList T Item Int32 
 Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | index is not a valid index in the collection. |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If value is null . |

 See Also 
#### Reference
 RowCollection Class Ranorex.Core.Data Namespace