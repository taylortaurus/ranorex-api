# Row.Item Property (Int32)

> **Summary:** Gets or sets the String value at the specified index.


| | RowItem Property (Int32) |
|---|---|

 
> **Summary:** Gets or sets the [String](https://docs.microsoft.com/dotnet/api/system.string) value at the specified index.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic string this[
	int index
] { get; set; }Public Default Property Item ( 
	index As Integer
) As String
	Get
	Set
```

 
#### Parameters
 index Type: System Int32 
 
#### Property Value
 Type: String Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | index is not a valid index in the collection. |

 See Also 
#### Reference
 Row Class Item Overload Ranorex.Core.Data Namespace