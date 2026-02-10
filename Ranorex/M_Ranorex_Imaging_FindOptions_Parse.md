# Imaging.FindOptions.Parse Method

> **Summary:** Parses the given String and returns a new ImagingFindOptions instance.


| | ImagingFindOptionsParse Method |
|---|---|

 
> **Summary:** Parses the given [String](https://docs.microsoft.com/dotnet/api/system.string) and returns a new [Imaging FindOptions](T_Ranorex_Imaging_FindOptions.md) instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static ImagingFindOptions Parse(
	string findOptionsString
)Public Shared Function Parse ( 
	findOptionsString As String
) As ImagingFindOptions
```

 
#### Parameters
 findOptionsString Type: System String 
 A string representing the find options. 
#### Return Value
 Type: Imaging FindOptions 
 A new Imaging FindOptions corresponding to the given String . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If findOptionsString is null . |
| [FormatException](https://docs.microsoft.com/dotnet/api/system.formatexception) | If findOptionsString has an invalid format. |

 See Also 
#### Reference
 Imaging FindOptions Class Ranorex Namespace