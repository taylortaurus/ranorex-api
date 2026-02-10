# CachedResourceManager.GetObject Method (String, CultureInfo)

> **Summary:** Gets the value of the Object resource localized for the specified culture.


| | CachedResourceManagerGetObject Method (String, CultureInfo) |
|---|---|

 
> **Summary:** Gets the value of the [Object](https://docs.microsoft.com/dotnet/api/system.object) resource localized for the specified culture.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic override Object GetObject(
	string name,
	CultureInfo culture
)Public Overrides Function GetObject ( 
	name As String,
	culture As CultureInfo
) As Object
```

 
#### Parameters
 name Type: System String 
 The name of the resource to get. culture Type: System.Globalization CultureInfo 
 The CultureInfo object that represents the culture for which the resource is localized. Note that if the resource is not localized for this culture, the lookup will fall back using the culture's Parent property, stopping after checking in the neutral culture. If this value is null, the CultureInfo is obtained using the culture's CurrentUICulture property. 
#### Return Value
 Type: Object 
 The value of the resource, localized for the specified culture. If a "best match" is not possible, null is returned. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | The name parameter is null . |
| [MissingManifestResourceException](https://docs.microsoft.com/dotnet/api/system.resources.missingmanifestresourceexception) | No usable set of resources have been found, and there are no neutral culture resources. |

 See Also 
#### Reference
 CachedResourceManager Class GetObject Overload Ranorex.Core Namespace