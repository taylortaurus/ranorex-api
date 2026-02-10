# DataRangeSet.Parse Method

> **Summary:** Parse a DataRangeSet from a given string. Valid strings are e.g. '10,20', '10-20,30-40' or '10,20,30,40-50,60-90,2'.


| | DataRangeSetParse Method |
|---|---|

 
> **Summary:** Parse a [DataRangeSet](T_Ranorex_Core_Testing_DataRangeSet.md) from a given string. Valid strings are e.g. '10,20', '10-20,30-40' or '10,20,30,40-50,60-90,2'.
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static DataRangeSet Parse(
	string s
)Public Shared Function Parse ( 
	s As String
) As DataRangeSet
```

 
#### Parameters
 s Type: System String 
 The string to parse the DataRangeSet from. 
#### Return Value
 Type: DataRangeSet 
 A new DataRangeSet instance that contains the ranges parsed from s . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If s is null. |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If s is empty or not a valid DataRangeSet string. |

 See Also 
#### Reference
 DataRangeSet Class Ranorex.Core.Testing Namespace