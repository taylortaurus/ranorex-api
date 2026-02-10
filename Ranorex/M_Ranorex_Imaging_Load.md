# Imaging.Load Method

> **Summary:** Loads a bitmap file.


| | ImagingLoad Method |
|---|---|

 
> **Summary:** Loads a bitmap file.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Bitmap Load(
	string filename
)Public Shared Function Load ( 
	filename As String
) As Bitmap
```

 
#### Parameters
 filename Type: System String 
 The filename of the bitmap. 
#### Return Value
 Type: Bitmap 
 The loaded bitmap. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If a bitmap cannot be loaded from the specified file. |

 See Also 
#### Reference
 Imaging Class Ranorex Namespace