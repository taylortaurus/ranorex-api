# Imaging.FindOptions.ToString Method (String)

> **Summary:** Returns a string representation of the instance using the specified format.


| | ImagingFindOptionsToString Method (String) |
|---|---|

 
> **Summary:** Returns a string representation of the instance using the specified format.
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
 The String specifying the format to use or null to use the default format (G). 
#### Return Value
 Type: String 
 A string representation of the instance. Remarks The following string values are valid for format : 
| Format String | Description and Associated Properties |
|---|---|
| g | General format, containing nomination of values. |
| s | Short format, no nomination of values. |

 See Also 
#### Reference
 Imaging FindOptions Class ToString Overload Ranorex Namespace