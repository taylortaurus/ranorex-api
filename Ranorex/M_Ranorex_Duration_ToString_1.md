# Duration.ToString Method (String)

> **Summary:** Returns a string representation of this instance.


| | DurationToString Method (String) |
|---|---|

 
> **Summary:** Returns a string representation of this instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic string ToString(
	string format
)Public Function ToString ( 
	format As String
) As String
```

 
#### Parameters
 format Type: System String 
 The String specifying the format to use or null to use the default format. 
#### Return Value
 Type: String 
 A string representation of this instance. Remarks The following string values are valid for format : 
| Format String | Description and Associated Properties |
|---|---|
| g | General format. Replaces the format string by **ms**, **s**, **m**, or **t** as appropriate regarding the value of this instance. |
| ms | Millisecond format. |
| s | Second format. |
| h | Hour format. |
| d | Day format. |
| t | Full format, equal to the format returned by [ToString ](https://docs.microsoft.com/dotnet/api/system.timespan.tostring#System_TimeSpan_ToString). |

 If you use capital letters for the string format, the precision of the returned string representation is extended by three decimal digits. Adding '0' as a suffix will result in non-significant zeros to always be displayed, e.g. 'g0'. See Also 
#### Reference
 Duration Class ToString Overload Ranorex Namespace