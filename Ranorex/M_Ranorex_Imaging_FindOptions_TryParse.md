# Imaging.FindOptions.TryParse Method

> **Summary:** Tries parsing the given String to a ImagingFindOptions instance.


| | ImagingFindOptionsTryParse Method |
|---|---|

 
> **Summary:** Tries parsing the given [String](https://docs.microsoft.com/dotnet/api/system.string) to a [Imaging FindOptions](T_Ranorex_Imaging_FindOptions.md) instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool TryParse(
	string findOptionsString,
	out ImagingFindOptions findOptions
)Public Shared Function TryParse ( 
	findOptionsString As String,
	<OutAttribute> ByRef findOptions As ImagingFindOptions
) As Boolean
```

 
#### Parameters
 findOptionsString Type: System String 
 A string representing the find options. findOptions Type: Ranorex Imaging FindOptions 
 When this method returns, contains a Imaging FindOptions instance if parsing succeeded, null otherwise. 
#### Return Value
 Type: Boolean 
 True if parsing succeeded, otherwise false . See Also 
#### Reference
 Imaging FindOptions Class Ranorex Namespace