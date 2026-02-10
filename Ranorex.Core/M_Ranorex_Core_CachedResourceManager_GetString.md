# CachedResourceManager.GetString Method (String)

> **Summary:** Returns the value of the specified String resource.


| | CachedResourceManagerGetString Method (String) |
|---|---|

 
> **Summary:** Returns the value of the specified [String](https://docs.microsoft.com/dotnet/api/system.string) resource.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic override string GetString(
	string name
)Public Overrides Function GetString ( 
	name As String
) As String
```

 
#### Parameters
 name Type: System String 
 The name of the resource to get. 
#### Return Value
 Type: String 
 The value of the resource localized for the caller's current culture settings. If a match is not possible, null is returned. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | The name parameter is null . |
| [InvalidOperationException](https://docs.microsoft.com/dotnet/api/system.invalidoperationexception) | The value of the specified resource is not a string. |
| [MissingManifestResourceException](https://docs.microsoft.com/dotnet/api/system.resources.missingmanifestresourceexception) | No usable set of resources has been found, and there are no neutral culture resources. |

 See Also 
#### Reference
 CachedResourceManager Class GetString Overload Ranorex.Core Namespace