# DataRange.Parse Method

> **Summary:** Parses a DataRange from a given string.


| | DataRangeParse Method |
|---|---|

 
> **Summary:** Parses a [DataRange](T_Ranorex_Core_Testing_DataRange.md) from a given string.
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static DataRange Parse(
	string s
)Public Shared Function Parse ( 
	s As String
) As DataRange
```

 
#### Parameters
 s Type: System String 
 The string to parse the datarange from. 
#### Return Value
 Type: DataRange 
 A new DataRange instance if parsing succeeded, null otherwise. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If s is null. |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If s is empty or has an invalid format that doesnt represent a [DataRange](T_Ranorex_Core_Testing_DataRange.md). |

 See Also 
#### Reference
 DataRange Class Ranorex.Core.Testing Namespace