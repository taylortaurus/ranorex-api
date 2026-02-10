# CachedResourceManager.GetObject Method (String)

> **Summary:** Returns the value of the specified Object resource.


| | CachedResourceManagerGetObject Method (String) |
|---|---|

 
> **Summary:** Returns the value of the specified [Object](https://docs.microsoft.com/dotnet/api/system.object) resource.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic override Object GetObject(
	string name
)Public Overrides Function GetObject ( 
	name As String
) As Object
```

 
#### Parameters
 name Type: System String 
 The name of the resource to get. 
#### Return Value
 Type: Object 
 The value of the resource localized for the caller's current culture settings. If a match is not possible, null is returned. The resource value can be null . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | The name parameter is null . |
| [MissingManifestResourceException](https://docs.microsoft.com/dotnet/api/system.resources.missingmanifestresourceexception) | No usable set of resources has been found, and there are no neutral culture resources. |

 See Also 
#### Reference
 CachedResourceManager Class GetObject Overload Ranorex.Core Namespace